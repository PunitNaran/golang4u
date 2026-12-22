---
title: "Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5"
date: 2026-12-13T09:00:00+00:00
author: "Punit Naran"
description: "Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5 Written by Michael Larabel in Linux Kernel on 12 December 2026 at 09:02 PM EST. "
tags: ["Go", "Community"]
draft: true
---

## Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5

A piece of NVIDIA hardware that has been sitting in embedded boards since 2018 is only now getting proper open-source graphics support — and it landed with the final round of `drm-misc-next` updates heading into the Linux 7.5 merge window.

### What Happened

The Nouveau driver, which remains the current upstream open-source driver for NVIDIA graphics ahead of the in-development Nova driver, has gained support for the Volta-based **GV11B** GPU. GV11B is the integrated Volta graphics block found in Jetson Xavier hardware, and it has been waiting on this patch series since 2018.

NVIDIA engineer **Mikko Perttunen** handled the remaining work to enable the GV11B GPU under Nouveau, according to Michael Larabel's report on the drm-misc-next pull.

### Why It Matters

The key detail here is that **NVIDIA Volta has no GPU System Processor (GSP)**. The Nova driver under development leans on GSP firmware handling, which means Volta-class hardware simply won't be covered there. Without Nouveau support, Volta GPUs in embedded hardware would have no realistic open-source kernel driver path at all. That makes this particular patch not just a nice-to-have for Jetson owners, but a genuine coverage gap being closed.

There's also the timeline: open-source patches for the closely related **GV10B** — the cut-down variant used in the Xavier NX configuration — have been floating around for close to a decade. Getting the full GV11B implementation done is what actually unlocks the higher-end parts.

### Key Details

- **GV11B specs enabled:** support for up to **512 CUDA cores** and **64 tensor cores**.
- **Hardware covered:** AGX Xavier and DRIVE AGX Xavier modules, alongside the broader Jetson Xavier line.
- **GV10B vs. GV11B:** GV10B is the reduced Xavier NX configuration with much older open-source patch history; GV11B is the full part.
- **Driver context:** this is Nouveau, not Nova — Volta's lack of GSP makes it out of scope for Nova.
- **Merge window:** the updates went out in the last drm-misc-next feature pull targeting Linux 7.5.

You can follow the same history on a local kernel tree the same way the DRM maintainers and reviewers do:

```bash
# Clone a kernel tree and inspect the drm-misc-next history for Nouveau
git clone --depth 50 git://git.anongit.example/linux.git   # or your preferred mirror
cd linux
git log --oneline origin/drm-misc-next -- drivers/gpu/drm/nouveau
```

### Also In This Pull: Broadcom V3D Cleanup

The same drm-misc-next batch isn't only good news. The pull **retires Broadcom V3D 3.3 and V3D 4.1 support** from the V3D kernel driver, and strips out **BCM7268** and **BCM7278** SoC support. The stated reason is a lack of external adoption, which in turn meant the code wasn't seeing meaningful driver testing — a maintenance burden the DRM tree has increasingly been willing to carry out.

That's the pattern the kernel's graphics subsystem keeps following: features get removed when nobody is left to test them. It's a pragmatic trade, even if it's unwelcome for anyone shipping older Broadcom silicon.

### What To Watch Next

GV11B support landing in drm-misc-next means it heads into the Linux 7.5 merge window. Whether distributions backport it to long-term kernels will depend on demand from the embedded and Jetson communities — the same communities that have been waiting on Volta graphics support since 2018.

For anyone running Jetson Xavier hardware on mainline kernels, this is the kind of change that turns a partially working system into a genuinely supported one.

Source: [Read the full article](https://www.phoronix.com/news/Nouveau-Linux-7.5-GV11B)

---

**Source:** [Open-Source Nouveau Driver Seeing NVIDIA GV11B Support With Linux 7.5](https://www.phoronix.com/news/Nouveau-Linux-7.5-GV11B)
