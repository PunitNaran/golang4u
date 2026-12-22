---
title: "Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5"
date: 2026-12-13T09:00:00+00:00
author: "Punit Naran"
description: "Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5 Written by Michael Larabel in Linux Kernel on 12 December 2026 at 09:02 PM EST. "
tags: ["Go", "Community"]
draft: true
---

## Volta Shows Up in Nouveau Ahead of Linux 7.5

The last round of `drm-misc-next` feature updates headed for the Linux 7.5 merge window landed today, and the headline item is a long-awaited one for open-source NVIDIA users: the upstream Nouveau driver has gained support for the Volta-based GV11B graphics processor.

### What Happened

Nouveau — the community driver that remains the upstream path for pre-Nova NVIDIA graphics — now covers the GV11B, the integrated Volta GPU found in NVIDIA's Jetson Xavier hardware since 2018. The work was finished by NVIDIA engineer Mikko Perttunen, who handled the remaining pieces needed to enable the GPU.

This isn't entirely new territory. Open-source patches have existed for close to a decade for the GV10B, the cut-down GPU configuration used in the Xavier NX. What's landing now is full GV11B support, covering the larger parts with up to 512 CUDA cores and 64 tensor cores as seen in the AGX Xavier and DRIVE AGX Xavier modules.

### Why It Matters

Volta is the awkward middle child of NVIDIA's GPU generations. It doesn't have the GPU System Processor (GSP) firmware interface that the in-development Nova driver relies on, which means Nova will never be the driver for these chips. That leaves Nouveau as the only realistic open-source option for Volta hardware, including the embedded and automotive Jetson parts that are widely deployed in industrial and robotics equipment.

For anyone running Xavier-class hardware — where the GPU is often the main compute resource, not just a display output — having the established upstream driver recognize the full GV11B configuration is more useful than a Nova port would be, simply because there is no Nova path here at all.

### Key Details

- **Driver:** Nouveau, the upstream pre-Nova NVIDIA graphics driver in the Linux kernel.
- **New support:** Volta-based GV11B graphics.
- **Hardware:** Jetson Xavier family hardware, in use since 2018, including AGX Xavier and DRIVE AGX Xavier.
- **Scale:** Up to 512 CUDA cores and 64 tensor cores in the full GV11B configuration.
- **Prior art:** Open-source patches existed for the cut-down GV10B used in Xavier NX for roughly a decade; full GV11B support waited until now.
- **Author of the enablement work:** NVIDIA engineer Mikko Perttunen.
- **Target:** Linux 7.5 merge window, via the final `drm-misc-next` pull of this cycle.

### The Rest of the Pull Request

The same `drm-misc-next` update also trims code elsewhere. The V3D kernel driver loses support for Broadcom V3D 3.3 and V3D 4.1, and the BCM7268 and BCM7278 SoC support is stripped out as well. The stated reason is a lack of external adoption and, as a result, limited driver testing — a familiar trade-off in kernel maintenance, where unmaintained code paths become a liability rather than a feature. Phoronix covered the removal in a prior piece on Broadcom V3D graphics support being retired over the lack of testing.

There's a broader pattern worth noting: the same merge window that adds a GPU configuration that took nearly ten years to land is also deleting driver support that couldn't justify its maintenance burden. Both directions matter for anyone depending on long-term kernel support for specific hardware — additions and removals are decided by who shows up to do the work and who is actually running the code in the field.

The GV11B work is expected to reach users through the Linux 7.5 merge window.

Source: [Read the full article](https://www.phoronix.com/news/Nouveau-Linux-7.5-GV11B)

---

**Source:** [Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5](https://www.phoronix.com/news/Nouveau-Linux-7.5-GV11B)
