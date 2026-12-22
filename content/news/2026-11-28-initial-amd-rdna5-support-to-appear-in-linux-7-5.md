---
title: "Initial AMD RDNA5 Support To Appear In Linux 7.5"
date: 2026-11-27T09:00:00+00:00
author: "Punit Naran"
description: "Initial AMD RDNA5 Support To Appear In Linux 7.5 Written by Michael Larabel in Radeon on 26 November 2026 at 08:55 PM EST. 4 Comments Earlier this mon"
tags: ["Go", "Community"]
draft: true
---

AMD's next-generation graphics silicon is starting to show up in the Linux kernel. Initial GFX13 / GC 13 support — the IP block expected to power RDNA5 GPUs — has been submitted to DRM-Next and is on track for the Linux 7.5 merge window.

## What happened

On 26 November 2026, Michael Larabel reported that a new round of AMD kernel graphics and compute driver changes went out to DRM-Next ahead of the Linux 7.5 merge window. The headline item is the first GFX13 enablement work. Earlier in the month, the initial GFX13 / GC 13 IP patches were posted; the timing means that bring-up work is now aligned with the Linux 7.5 kernel cycle rather than slipping to a later release.

The patches are explicitly early-stage. Larabel describes the RDNA5 support as "very initial/experimental" — enough to begin kernel bring-up, not enough to call functional for end users.

## Why it matters

Open-source AMD GPU support in Linux has always followed a pattern: the kernel starts carrying the new IP well before consumer cards ship, and each kernel release chips away at the gaps. GFX13 is the next step in that chain after GFX12, and getting the graphics controller, memory controller, and display engine into the tree early gives distro maintainers and hardware vendors time to iterate on driver fixes before any silicon reaches customers.

The practical takeaway is a timeline. Linux 7.5 will make its stable debut in Q1, and RDNA5 graphics cards are rumored to launch initially later in 2027. Kernel support landing in 7.5 means the driver work starts roughly a year ahead of the hardware.

## Key details

- **GFX13 / GC 13:** Initial support for the next-generation graphics IP block, presumed to back RDNA5. Experimental, bring-up only.
- **GMC 13:** A new graphics memory controller generation lands alongside the graphics controller.
- **SoC v2.0:** Additional system-on-chip support included in the same pull request.
- **DCN6:** More updates to Display Core Next 6, the display engine also likely used with RDNA5 hardware.
- **Bug fixes:** The remainder of the AMDGPU and AMDKFD changes in today's pull request amount to fixes rather than new features.

One notable absence: the initial GFX13 patches don't reveal much about the hardware itself. No new capabilities, feature flags, or architectural details are outlined yet. That's typical for first-touch enablement commits, where the goal is registering the IP rather than describing it, but it means the interesting parts — new instructions, new compute features, new media engines — are still to come.

## What to expect next

Follow-on kernel versions will keep refining AMD's open-source stack, as they have with every prior generation. For anyone tracking the work, the driver code lives in the AMDGPU and AMDKFD subsystems, and the DRM-Next branch is where it accumulates between merge windows.

If you want to see what your current system is running:

```bash
# Running kernel version and the driver bound to your GPU
uname -r
lspci -k | grep -A 3 -i 'VGA\|Display'

# AMDGPU module details
modinfo amdgpu | grep -E '^(filename|version|vermagic)'
```

Don't expect GFX13 support to work on anything today — the code is not in a mainline release yet, and even after it lands in 7.5 it will remain experimental until later kernel cycles harden it.

Source: [Read the full article](https://www.phoronix.com/news/AMD-RDNA5-Linux-7.5-Initial)

---

**Source:** [Initial AMD RDNA5 Support To Appear In Linux 7.5](https://www.phoronix.com/news/AMD-RDNA5-Linux-7.5-Initial)
