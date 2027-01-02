---
title: "Linux 7.5 Finally Enables HDR Support For Pre-Icelake Intel Laptops"
date: 2027-01-01T09:00:00+00:00
author: "Punit Naran"
description: "While Intel has been supporting High Dynamic Range (HDR) with their newer generations of iGPUs/dGPUs, a limitation not widely published was that it hasn't worked for older Intel la"
tags: ["Go", "Community"]
draft: true
---

## Linux 7.5 Finally Turns On HDR For Older Intel Laptops

If you've been staring at a pre-Icelake Intel laptop wondering why HDR never lit up under Linux, the fix has landed. Merged into `drm-next` on 31 December 2026, the changes finally enable High Dynamic Range output on early eDP laptop panels that Intel never actually supported for HDR despite the hardware being nominally capable.

### What Happened

Intel has supported HDR on its newer generations of integrated and discrete GPUs for some time, but one limitation was never widely published: HDR simply did not work on older Intel laptops with pre-Icelake hardware. The gap wasn't a missing capability so much as a missing plumbing detail — metadata decoding on those machines happens through a different path than on current silicon.

Independent developer Yitian Shao spent time extending the i915 DRM kernel driver so HDR works on pre-Icelake eDP panels. On those early models, metadata decoding is done through the Intel AUX HDR interface rather than the gamut metadata DIP used by newer Intel hardware. Intel employed that AUX HDR interface before VESA standardized HDR backlight control and metadata signaling in later eDP specifications — so this is essentially Linux catching up to an Intel-proprietary interim standard.

The patches were merged as part of the DRM fixes in advance of Linux 7.5-rc1, which is due out on Sunday.

### Why It Matters

HDR on a laptop panel is not a cosmetic nicety for a lot of people — it's the difference between a washed-out image and the contrast range the panel was built to show. Machines with pre-Icelake graphics chips have been sitting on capable HDR panels that Linux effectively treated as SDR-only, and the reason was obscure enough that most users never even diagnosed it.

There's also a maintenance angle worth noting: this is another example of the i915 driver carrying forward Intel's transitional interfaces. As VESA-standardized eDP HDR signaling took over, the AUX HDR path risked becoming dead code on older platforms. Keeping it working preserves HDR support for a large installed base of laptops that Intel itself has moved past.

### Checking Your Kernel And Displays

Once 7.5 lands in your distro's kernel, you can confirm what you're running and what display outputs the DRM subsystem has registered:

```bash
# Kernel version — HDR support for pre-Icelake eDP panels lands in 7.5
uname -r

# List registered display connectors and their state
for p in /sys/class/drm/card*-*/status; do
    echo "$p: $(cat "$p")"
done
```

If you're on a distro kernel that still reports 7.4 or earlier, the pre-Icelake HDR work is not yet in the build you're running.

### What Else Came In The Same Pull

The Direct Rendering Manager pull request carried a batch of other Intel Xe and i915 fixes alongside the HDR work.

**Xe:**

- dma-buf, prefetch and BO migration fixes
- VM bind/unbind and user fence fixes
- GuC PC frequency bounds fixes
- VM/BO teardown ordering fixes
- VF BO sleep evict fix
- SVM get pages retry limit fix
- Parallel WQ snapshot fix
- Fix resume racing a pending suspend

**i915:**

- Sanity check GuC-reported hwconfig table size
- Don't WARN for a missing DPLL0 override bit on SKL/derivatives
- Validate the CPD entry offset before manifest read for HUC and GSC
- Fix OOB access of `reset_engine_count` for compute class
- Bump surface alignment to 32K on MTL for async flips
- Fix error handling onion in `intel_framebuffer_init()`
- Fix VSC DSP when PSR/PR is enabled
- Avoid out of bounds access in PM demand port clock readout
- **Fix HDR on eDP panels which use Intel AUX HDR**

**Nouveau:**

- Add fuse clock enable fix for Tegra
- Final Tegra GV11B devicetree enable

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-Older-Laptops-HDR)
