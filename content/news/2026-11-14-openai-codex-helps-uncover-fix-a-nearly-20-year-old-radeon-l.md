---
title: "OpenAI Codex Helps Uncover & Fix A Nearly 20 Year Old Radeon Linux Driver Bug"
date: 2026-11-13T09:00:00+00:00
author: "Punit Naran"
description: "OpenAI Codex Helps Uncover &amp; Fix A Nearly 20 Year Old Radeon Linux Driver Bug Written by Michael Larabel in Radeon on 12 November 2026 at 08:41 PM"
tags: ["Go", "Community"]
draft: true
---

## A Nearly 20-Year-Old Radeon Driver Bug, Squashed With Help From Codex

Some bugs in graphics drivers just refuse to die. This one survived almost two decades, outliving the hardware it affected, the vendor's official support for it, and likely multiple maintainers who never saw it. Now a fix for the Unified Video Decoding (UVD) block on R6xx-era GPUs is headed into the Linux 7.5 kernel — and OpenAI's Codex helped track it down.

### What Happened

Today's batch of AMD kernel graphics and compute driver patches, destined for the Linux 7.5 merge window that opens at year's end, includes a fix for video corruption on Radeon HD 2000/3000-era hardware. The nearly twenty-year-old cards aren't something AMD has officially maintained in many years, but an open-source contributor named Ted Bullock took the task on after running into decoding problems on his own machine.

His report: video corruption on an older iMac7,1 (RV610/M74, device ID 1002:94c8). When the decoder was reading compressed video from system memory while the GPU was simultaneously drawing, frames came out corrupted. Moving the input buffer to VRAM made frames decode correctly. Disabling graphics draws also stopped the corruption — a strong hint that the UVD block and the graphics engine were fighting over the same memory.

The proposed fix keeps UVD buffers in VRAM for this family of devices, something the driver already does for some other chips.

```text
Affected chips (RV6xx decoder path + legacy R600 firmware):
  RV610, RV620, RV630, RV635, RV670

Reported hardware: iMac7,1 — RV610/M74, PCI ID 1002:94c8
Tested on: Debian
Tooling: Codex, used for investigation, testing, and the patch
```

Bullock was careful to flag the limits of his own testing, noting that these chips share the RV6xx decoder path and legacy R600 firmware so they're "likely to have the same hardware requirements," and that "someone with the other hardware would need to verify that." The patch was accepted, and it's on its way into Linux 7.5 via today's pull request.

### Why It Matters

This is a rare case of a legacy corner of the Linux graphics stack getting attention years after the vendor walked away. R6xx hardware is ancient by GPU standards, and nobody outside the community was going to chase down a memory-aliasing quirk in the UVD block. The contributor-driven model is exactly how long-tail hardware support tends to survive in Linux — but the notable part here is the tooling.

Bullock states plainly: "I used Codex to help with the investigation, testing and patch." That's an AI assistant doing genuine debugging work — reproducing a corruption scenario, narrowing the conditions, and drafting a kernel patch — on code written roughly two decades ago, in a driver path most modern developers have never touched. It also comes from a *new* open-source contributor, which is a useful data point about how low the barrier to contributing kernel patches is starting to look.

### Key Details

- **Bug:** UVD video corruption when the decoder read compressed video from system memory while the GPU was drawing.
- **Workaround that revealed the cause:** moving input to VRAM fixed it; disabling graphics draws also stopped it.
- **Fix:** keep UVD buffers in VRAM for the RV6xx family, matching what the driver already does for some other chips.
- **Chips covered:** RV610, RV620, RV630, RV635, RV670 — pending verification from owners of the other hardware.
- **Status:** patch accepted, queued in today's AMD pull request for Linux 7.5.

### The Rest Of The Pull Request

The R6xx UVD fix is the headline, but the rest of the batch is a routine, sizeable dump of fixes and enablement work across the stack:

- **amdgpu:** DCN 6 DML2, VCE, GC 11.0.2 and GC 12.1, SMU 15/15.0.8, IMU firmware cleanup, TLB fence handling, JPEG type4 packets, UALink and RAS updates, UserQ, GEM_OP, CS IB parsing, GPU reset and GPUVM fixes, NBIO updates, DC CRC/pstate/replay/FAMS, MES debug extension, SR-IOV, HDMI 2.x, DSC, more display KUNIT tests, SPM rework, VRR/freesync and HDR fixes, eDP/LVDS, backlight, non-DC audio, removal of fence ops->release(), and debugfs/documentation fixes.
- **amdkfd:** SVM, CRIU, WPTR BO eviction fence handling, trap handler, dma-buf handling, CRAT cleanup, support for discontiguous and CPU-less NUMA topologies, and profiler locking/perfmon clocking fixes.
- **drm:** EDID parsing support for HDMI 2.2 FRL rates from the SCDS.
- **radeon:** ATRM bounds checking plus the R6xx UVD fix.
- **UAPI:** KFD profiler version bumped to note the perfmon clocking fix.

Notably absent this week: the AMD GFX13 (RDNA5) patches, which may land next.

---

**Source:** [OpenAI Codex Helps Uncover & Fix A Nearly 20 Year Old Radeon Linux Driver Bug](https://www.phoronix.com/news/Codex-R600-UVD-FIx-Linux-7.5)
