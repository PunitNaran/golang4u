---
title: "Linux 7.5 Drops Most ARM32 Board Files, Adds Apple M4 Pro/Max + M5 & Qualcomm Maili"
date: 2026-12-24T09:00:00+00:00
author: "Punit Naran"
description: "Merged to Linux 7.5 Git was a very large update to the SoC tree -- including the many ARM and RISC-V Device Trees. This Linux 7.5 merge was about 50% larger than what hit the SoC t"
tags: ["Go", "Community"]
draft: true
---

## Linux 7.5 Cleans House and Adds Big New Silicon

The SoC tree just took one of the biggest hits it has seen in a long while, and Linux 7.5 is where the consequences land. The merge that went into Linux 7.5 Git was roughly 50% larger than the entire SoC update for the Linux 7.4 cycle — and a big chunk of that size is code being *removed*, not added.

## What Happened

With Linux 7.3 now declared the 2026 LTS kernel, the long-planned purge of legacy ARM code finally merged. Most of the remaining ARM32 board files — the pre-Device Tree targets — are gone. Platform support for No MMU and ARM1136r2-based SoCs was also dropped following their earlier deprecation.

The clean-up lightened the tree by 54k lines of old ARM code.

Two NOMMU platforms survived the purge: m68k Coldfire 2/3 from 1994 and later, and the SuperH J2. Those remain maintained.

Alongside the deletions, the same merge brought new ARM64 and RISC-V Device Tree files, new SoCs, and new board support.

## Why It Matters

If you maintain or ship a board that was still relying on those old ARM32 board files, Linux 7.5 is the release where that support disappears. Anything not converted to Device Tree is out. Conversely, the 54k-line reduction keeps the kernel tree smaller and easier to navigate as ARM64 and RISC-V take over the bulk of new work.

For the ARM64 and RISC-V side, this merge is a snapshot of where the platform is heading: more Apple silicon, more Qualcomm, more RISC-V FPGA targets, and a handful of vendors that had been carrying support downstream finally landing in mainline.

## Key Details

**New ARM SoCs**
- Apple M4 Pro / M4 Max / M5 initial targets. These exist to foster further mainline development — right now they boot you to a console with minimal functionality.
- Rockchip RK3506, built on three Cortex-A7 cores.
- Qualcomm Kuno, a single Cortex-A7 design.
- Allwinner A733, Allwinner's current fastest SoC.
- Qualcomm Maili, a new SoC using eight Oryon-3 cores.

**New RISC-V additions**
- MIPS Boston, an FPGA-based development board for the P8700 RISC-V core.
- CVA6, an FPGA-based RISC-V implementation from the OpenHW Group.
- Tenstorrent Atlantis, featuring eight high-end RISC-V Ascalon cores.

**New boards**
- ASUS Ascent QN10 and HP OmniBook Ultra kg0xxx for Snapdragon X2 designs.

**Ambarella lands in mainline**

Ambarella, a California company around since 2004 focused on SoCs for computer vision and AI edge applications, now has mainline support. The CV75 platform is what merged for Linux 7.5. Until now the vendor carried its Linux support downstream.

**Raspberry Pi progress**

Linux 7.5 adds a patch for reboot mode support that interacts with the Raspberry Pi firmware, useful for A/B update schemes. The Raspberry Pi PMIC driver is also finally mainline.

**Apple silicon commentary**

The author notes that Aurora Silicon is working out surprisingly well in initial tests on an Apple M6 Mac Mini — a reminder that the M-series targets in this merge are early groundwork rather than a finished driver story.

## Checking What Landed

If you want to see the scale of the churn for yourself, the Device Tree sources are the fastest way in:

```bash
# Clone and inspect the Linux tree
git clone --depth 1 git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux

# Count ARM32 board files vs. Device Tree files
find arch/arm -name '*.c' | wc -l
find arch/arm64/boot/dts -name '*.dts' | wc -l

# Look for the newly added SoC Device Trees
ls arch/arm64/boot/dts/apple/
ls arch/riscv/boot/dts/
```

The full list of SoC changes for Linux 7.5 lives in the set of pull requests now in Linux Git — worth reading if you're tracking which of these targets is actually usable versus which is still a boot-to-console placeholder.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-SoC)
