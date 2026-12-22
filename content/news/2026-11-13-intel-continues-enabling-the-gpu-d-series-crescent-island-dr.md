---
title: "Intel Continues Enabling The GPU D-Series 'Crescent Island' Driver Support For Linux 7.5"
date: 2026-11-11T09:00:00+00:00
author: "Punit Naran"
description: "Intel Continues Enabling The GPU D-Series &quot;Crescent Island&quot; Driver Support For Linux 7.5 Written by Michael Larabel in Intel on 11 November "
tags: ["Go", "Community"]
draft: true
---

Intel's Crescent Island discrete graphics and AI hardware has been accumulating kernel support quietly for over a year, and the latest round of patches lands in Linux 7.5 — the first stable kernel series of 2027. The work is coming through the Xe driver stack, with a fresh `drm-xe-next` pull request submitted to DRM-Next focused heavily on sensors and error reporting.

## What Happened

Intel's Crescent Island Xe3P-based AI accelerator hardware — now branded the Intel GPU D Series — continues to see steady Linux kernel driver activity. Intel software engineers began pushing Crescent Island patches shortly after Intel announced the hardware last October, and that effort has carried on through the year.

The newest batch, submitted via `drm-xe-next` to DRM-Next, centers on hardware monitoring and reliability features:

- **Temperature sensor handling for the Xe HWMON code** — the hardware monitoring subsystem gains support for reading thermal sensors on the Xe hardware.
- **Platform-reported VRAM thermal channels** — video memory gets its own temperature reporting path.
- **PCIe and memory controller temperature support** — extending sensor coverage beyond the GPU die itself.
- **Common Platform Error Record (CPER) logging for RAS errors** — a standardized format for logging reliability, availability, and serviceability events.
- **OOBMSM telemetry "OCode" late binding support** for Crescent Island.
- **Handling for memory double-bit ECC errors** — the unrecoverable class of ECC faults, as opposed to correctable single-bit errors.

## Why It Matters

Sensor and error-reporting support is the unglamorous part of driver development, but it's the part that determines whether a piece of hardware is viable in a server rack. A GPU that can report its own temperatures, its PCIe link temperature, and its memory controller temperature can be managed by existing thermal tooling in a data center. A GPU that can log CPER records means failures leave a traceable record rather than silently hanging a workload.

The ECC handling is notable specifically because it covers double-bit errors. Single-bit errors get corrected transparently; double-bit errors are the ones that corrupt data and typically require the driver to take action. Adding explicit handling for them is a signal that the driver is being prepared for production deployments where silent memory corruption isn't acceptable.

The timeline is also worth noting. Linux 7.5 will be the first stable kernel series of 2027, and Intel has been working Crescent Island support since roughly a year ago. That's a long runway, and it suggests the driver is being built out in the open well before the hardware ships rather than being rushed into shape at launch.

## The Bigger Picture

The Xe driver work isn't exclusive to Crescent Island — the same pull request carries other Xe driver changes accumulating for Linux 7.5 alongside the D-Series additions. That's the benefit of the drm-xe-next tree: new Intel discrete GPU support builds on shared infrastructure rather than forking into a separate stack.

For anyone tracking Intel's discrete GPU ambitions on Linux, the DRM-Next pull requests are the leading indicator. Feature commits here show up in stable kernels months later, so what lands in 7.5 now is a preview of what will be available when the hardware reaches users next year.

Source: [Read the full article](https://www.phoronix.com/news/More-Intel-D-Series-Linux-7.5)

---

**Source:** [Intel Continues Enabling The GPU D-Series 'Crescent Island' Driver Support For Linux 7.5](https://www.phoronix.com/news/More-Intel-D-Series-Linux-7.5)
