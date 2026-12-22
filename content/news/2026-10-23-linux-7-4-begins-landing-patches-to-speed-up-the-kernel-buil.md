---
title: "Linux 7.4 Begins Landing Patches To Speed Up The Kernel Build Process"
date: 2026-10-22T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.4 Begins Landing Patches To Speed Up The Kernel Build Process Written by Michael Larabel in Linux Kernel on 21 October 2026 at 08:52 PM EDT. 1"
tags: ["Go", "Community"]
draft: true
---

Kernel builds are one of those chores every systems programmer endures, and the Linux kernel has now absorbed a serious round of optimizations aimed squarely at cutting that wait. A set of Kbuild patches written by Arm engineer Lorenzo Stoakes has begun merging into Linux 7.4, with the goal of making full and incremental builds noticeably faster.

## What happened

The initial batch of build-speed patches was merged for Linux 7.4 today as part of the Kbuild changes. This is the first tranche of a much larger effort that has been tracked since early September, when a surprising source surfaced: AI-generated code that Phoronix described as "hideous" but that nonetheless uncovered major bottlenecks in the kernel compilation path.

Those bottlenecks were not compiler-specific. The resulting improvements apply to both GCC and LLVM/Clang, which matters because it means the gains are not tied to one toolchain choice. Much of the work centers on eliminating single-threaded bottlenecks and other serialization in the build pipeline — the kind of places where adding more cores or a faster machine simply stops helping.

The full patch series, as evaluated so far, has been reported to yield kernel builds roughly **36% faster** and incremental builds roughly **70% faster**. That full series was covered in the Phoronix special *Approaching A 10 Second Linux Kernel Build*. The changes merged for 7.4 are the starting point, not the finish line.

## Why it matters

Build time is developer time. When a full kernel build takes meaningfully longer, the cost compounds across every commit, bisect, config experiment, and CI run in between. Incremental rebuilds are usually the bigger pain point in practice — a change that should take seconds can drag on because of bookkeeping work in the build system — and the reported ~70% improvement on incremental builds is the more striking of the two figures.

There is also a tooling angle. Rewriting pieces of the build machinery, such as `mksysmap`, in C rather than shell moves that work into a program that can be compiled once and run quickly instead of spawning interpreters repeatedly. Caching more `cc-option` and `ld-option` results attacks a similar problem: the build system repeatedly asking the compiler and linker the same questions.

## Key details of the merged changes

- **Avoid allocating `.modinfo` in `vmlinux`** — dropping unnecessary data from the final image.
- **Speeding up `kallsyms`** — the symbol table generation step is a known hotspot.
- **Removing unnecessary sorting** during the build.
- **Only emitting relocations on the final `vmlinux` link**, rather than doing that work earlier and repeatedly.
- **Re-implementing `mksysmap` in C** instead of shell.
- **Caching more `cc-option` and `ld-option` results** to avoid redundant compiler/linker probing.
- **Using `pigz` where available** for faster Gzip compression.

All of these landed as part of the Kbuild pull request merged today.

## Measuring the impact

If you build kernels yourself, the practical way to see the effect is the obvious one:

```bash
# Full kernel build using every available core
make -j"$(nproc)"

# Incremental rebuild after touching a source file
make -j"$(nproc)"
```

Results will vary by hardware, toolchain, and configuration, so the only meaningful comparison is before and after on the same machine. Fresh kernel build benchmarks are planned once Linux 7.4-rc1 is tagged, which will show the measurable impact of the changes merged so far — with the remainder of the patch series still to come.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-Kbuild)

---

**Source:** [Linux 7.4 Begins Landing Patches To Speed Up The Kernel Build Process](https://www.phoronix.com/news/Linux-7.4-Kbuild)
