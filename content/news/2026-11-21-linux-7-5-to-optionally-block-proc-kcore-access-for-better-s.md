---
title: "Linux 7.5 To Optionally Block /proc/kcore Access For Better Security"
date: 2026-11-19T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.5 To Optionally Block /proc/kcore Access For Better Security Written by Michael Larabel in Linux Kernel on 19 November 2026 at 05:03 PM EST. 8"
tags: ["Go", "Community"]
draft: true
---

A single file in `/proc` hands out the entire contents of physical RAM in ELF core dump format. For most Linux users that's an academic curiosity; for anyone hardening a production host, it's a capability worth being able to switch off. Linux 7.5 is about to make that switch a boot-time option.

## What happened

A patch queued ahead of the Linux 7.5 merge window adds a `kcore=` kernel command-line parameter that lets administrators disable `/proc/kcore` access at boot time. It was authored by Chris Down and picked up into the `vfs-7.5.procfs` branch of the `vfs/vfs.git` tree. With the patch now sitting in a VFS 7.5 branch, the expectation is that it will be submitted for the Linux 7.5 merge window, which is a little over a month away.

The default remains `on`, so nothing changes for typical builds that enable `CONFIG_PROC_KCORE`. The restriction is opt-in.

## Why it matters

`/proc/kcore` is a virtual read-only file exposing the full contents of the system's physical memory and kernel virtual address space, formatted as an ELF core dump. It has legitimate uses: live kernel debugging, memory forensics, ELF inspection, and tools like `drgn` and `crash`.

Access is already restricted to root or processes holding `CAP_SYS_RAWIO`, which is a sensible gate — reading all of RAM is a big deal. But as Chris Down points out in the patch rationale, `CAP_SYS_RAWIO` may be granted for hardware access without any intent to hand a process general-purpose RAM access. And `/proc/kcore` hands out more than that: it also gives away the KASLR layout.

The comparison Down draws is with BPF. Reading kernel memory via BPF requires `CAP_BPF` and `CAP_PERFMON`, so the exposure isn't categorically new. The distinction is that a process can hold `CAP_SYS_RAWIO` without holding either BPF capability. `CONFIG_STRICT_DEVMEM` already closes this hole for `/dev/mem`; `/proc/kcore` otherwise provides the same general-purpose RAM reading capability.

Today, on a kernel built with `CONFIG_PROC_KCORE=y`, there are only two ways to block it:

- **`lockdown=confidentiality`** — works, but also disables a lot of other things you may not want to lose, including kprobes and `bpf_probe_read_kernel()`.
- **An LSM** — functional, but heavyweight for what amounts to a single toggle.

The practical consequence, per the patch message, is that operators who want `/proc/kcore` off on some hosts and on for others currently have to build and maintain two separate kernel images. A boot parameter collapses that back down to one image with per-host policy.

## Key details

- **New parameter:** `kcore=`, with `kcore=off` disabling `/proc/kcore` at boot.
- **Default:** `on`. No behavior change for existing systems.
- **Prerequisite:** `CONFIG_PROC_KCORE` must be enabled in the kernel build for the option to apply.
- **Author:** Chris Down.
- **Current location:** `vfs-7.5.procfs` branch in `vfs/vfs.git`.
- **Target:** Linux 7.5 merge window.

## Turning it off

For a host where `/proc/kcore` isn't needed, disabling it is a kernel command-line change:

```
# Add to your bootloader kernel command line, e.g. GRUB_CMDLINE_LINUX
kcore=off
```

The parameter only has an effect on kernels compiled with `CONFIG_PROC_KCORE=y`; on builds where the option is absent, `/proc/kcore` isn't available regardless. Hosts that rely on `drgn`, `crash`, or other kernel-memory debugging tools should leave the default `on` value in place, since the whole point of the patch is to let one kernel image serve both use cases rather than forcing a split.

For anyone managing heterogeneous fleets — debugging-capable development machines alongside locked-down production systems — this is the kind of small, surgical option that removes a real maintenance burden. It's also a reminder that capability granularity in Linux is worth auditing: `CAP_SYS_RAWIO` is broader than it looks, and `/proc/kcore` is one of the places that breadth becomes visible.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-Restrict-proc-kcore)

---

**Source:** [Linux 7.5 To Optionally Block /proc/kcore Access For Better Security](https://www.phoronix.com/news/Linux-7.5-Restrict-proc-kcore)
