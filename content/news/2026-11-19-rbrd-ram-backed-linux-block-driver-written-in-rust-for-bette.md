---
title: "RBRD: RAM-Backed Linux Block Driver Written In Rust For Better Safety But Slower Performance"
date: 2026-11-18T09:00:00+00:00
author: "Punit Naran"
description: "RBRD: RAM-Backed Linux Block Driver Written In Rust For Better Safety But Slower Performance Written by Michael Larabel in Linux Kernel on 17 November"
tags: ["Go", "Community"]
draft: true
---

## Rust Comes To The RAM Disk

Linux already has a RAM-backed block device driver — `brd`, written in C. A patch series posted to the Linux kernel mailing list now introduces **RBRD**, a Rust implementation of the same "true" block device that lives entirely in memory, and it comes with a measurable performance cost the developers consider worthwhile.

## What Happened

Michael Larabel reported on 17 November 2026 that patches for RBRD went out for review on the Linux kernel mailing list. RBRD is described as the Rust-based version of BRD, the existing C driver that provides a virtual block device backed by RAM.

The core difference is how the two drivers handle concurrent access. RBRD is written so that a read and a write copy to the same page never occur simultaneously. That guarantee exists specifically to avoid undefined behavior under Rust's safety rules — the C driver makes no such promise, and Rust's ownership and aliasing model simply doesn't allow the same pattern without extra synchronization.

That safety comes at a price, and the patch notes quantify it honestly rather than burying it.

```text
Writes:  -19%  (single thread)
         -22%  (eight threads)
Reads:   -2% to -10%

8-thread reads with a single device-wide lock:
         -20% to -28% vs brd
```

The RBRD authors are candid that not all of the slowdown is attributable to locking: "The gap has not been profiled yet, so not all of it is necessarily due to the lock. With a single lock for the whole device instead of one per page, 8-thread reads were 20-28% slower than brd."

## Why It Matters

A RAM-backed block device is a testing and simulation tool. It shows up in benchmarking, filesystem testing, kernel development work, and any workflow that needs fast I/O without touching real storage. With current memory pricing and availability, using tens of gigabytes as a block device is niche — but the use case hasn't disappeared, and `brd` remains a standard part of that toolkit.

So the question RBRD raises is whether memory safety in the kernel is worth single-digit-to-low-double-digit throughput. The developers' answer, from the patch description:

> "We think this is a small price for page integrity: a RAM disk is still far faster than any real device, and a block device should never return data that was never written."

That framing is the interesting part. A RAM disk is already an order of magnitude faster than real storage, so a 19% loss on writes doesn't change the fundamental character of the device. Meanwhile, the correctness property being bought — never returning data that was never written — is exactly the kind of guarantee that's hard to verify by inspection in a C block driver.

It's also worth noting the trade-off is documented rather than hand-waved. The patch explicitly calls out that the implementation currently uses one lock for the entire device rather than per-page locks, and that this is a known contributor to the read regression at higher thread counts. That's a concrete optimization path, not a dead end.

## Key Details

- **RBRD** is a Rust implementation of a RAM-backed "true" block device for Linux.
- **BRD** is the existing C-based equivalent it's being compared against.
- RBRD guarantees a read and a write copy to the same page never happen at once, to avoid undefined behavior in Rust.
- Write performance: ~19% slower single-threaded, ~22% slower across eight threads.
- Read performance: 2–10% slower.
- With a single device-wide lock instead of per-page locks, eight-thread reads were 20–28% slower than `brd`.
- The gap has not yet been profiled, so locking may not account for all of it.
- The patch series is currently out for review on the Linux kernel mailing list.

If you work with `brd` today, RBRD is worth watching through review — the trade-off is small enough that the decision may come down to whether you value the stronger page-integrity guarantee in kernel-adjacent tooling.

Source: [Read the full article](https://www.phoronix.com/news/RBRD-Rust-Linux-RAM-Driver)

---

**Source:** [RBRD: RAM-Backed Linux Block Driver Written In Rust For Better Safety But Slower Performance](https://www.phoronix.com/news/RBRD-Rust-Linux-RAM-Driver)
