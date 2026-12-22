---
title: "RISC-V Has A Nice Portable Performance Optimization With Linux 7.4"
date: 2026-10-30T09:00:00+00:00
author: "Punit Naran"
description: "RISC-V Has A Nice Portable Performance Optimization With Linux 7.4 Written by Michael Larabel in RISC-V on 29 October 2026 at 08:36 PM EDT. 3 Comments"
tags: ["Go", "Community"]
draft: true
---

RISC-V has spent years chasing x86 and ARM on raw throughput, and one of the quieter performance gaps has been how the kernel handles unaligned memory accesses. With the RISC-V pull request for the Linux 7.4 kernel now merged to Git, that gap gets noticeably narrower — and, more importantly, the fix becomes portable across every RISC-V kernel build rather than just the handful that opted in at compile time.

## What happened

Tenstorrent landed a RISC-V optimization in the Linux 7.3 kernel that lets the kernel skip software aligning when copying to or from user space, on hardware that can natively handle fast misaligned memory accesses. In testing conducted by Tenstorrent, that produced bandwidth improvements of up to 11%.

The catch: in Linux 7.3 the support had to be compiled in. That made it unusable as a general-purpose default, because a single kernel build has to run across a mix of RISC-V hardware — and not every RISC-V part supports fast misaligned accesses.

With Linux 7.4, that decision moves from build time to run time. The check for `HAVE_EFFICIENT_UNALIGNED_ACCESS` is now evaluated when the kernel boots rather than being baked in by whoever built the image.

```text
Linux 7.3:  fast misaligned copy support = compile-time opt-in (not portable)
Linux 7.4:  HAVE_EFFICIENT_UNALIGNED_ACCESS = detected at run time (portable)
```

The result is that distribution RISC-V kernels and other generic builds can ship the optimization and let each machine use it only if the underlying hardware supports it.

## Why it matters

Copying data between kernel and user space is one of the most common operations in any workload — `read()`, `write()`, pipes, sockets, and the syscall glue underneath them all touch it. When a buffer isn't naturally aligned, the kernel normally has to fall back to byte-at-a-time or otherwise software-assisted copying, which is slow and burns cycles that could go to the actual work.

Making that path conditional at run time also solves a real distribution problem. Distros generally build one kernel that has to boot on heterogeneous hardware. Compile-time features that help some boards and break others never get enabled. Run-time detection turns an 11% bandwidth win on capable hardware into a safe default for everyone, with no downside on hardware that lacks the capability.

## Key details

- The optimization skips software aligning in user copy paths when fast unaligned access is available.
- It was originally merged for Linux 7.3 by Tenstorrent, requiring compile-in support.
- Tenstorrent measured bandwidth improvements of up to 11% in their tests.
- Linux 7.4 moves the `HAVE_EFFICIENT_UNALIGNED_ACCESS` check to run time, so generic and distribution RISC-V kernels can carry it.
- The change arrived as part of the RISC-V pull request merged to Git for Linux 7.4.

## Other RISC-V changes in Linux 7.4

The unaligned-access win isn't the only item in this pull request. Linux 7.4 also brings RISC-V:

- Support for crash hot-plug
- Optimized code paths involving some page table functions
- An optimization during context switching
- The "B" RISC-V ISA extension added to hwcap and hwprobe reporting
- Support for reporting the RISC-V `Zic64b` ISA extension

The hwcap and hwprobe additions are worth noting alongside the copy optimization: userspace tooling and runtime libraries get a cleaner way to discover which ISA extensions a given CPU actually exposes, which is exactly the kind of information that makes run-time feature detection practical across a fragmented architecture.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-RISC-V)

---

**Source:** [RISC-V Has A Nice Portable Performance Optimization With Linux 7.4](https://www.phoronix.com/news/Linux-7.4-RISC-V)
