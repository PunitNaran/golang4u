---
title: "Intel Continues Enabling The GPU D-Series 'Crescent Island' Driver Support For Linux 7.5"
date: 2026-11-11T09:00:00+00:00
author: "Punit Naran"
description: "Intel Continues Enabling The GPU D-Series &quot;Crescent Island&quot; Driver Support For Linux 7.5 Written by Michael Larabel in Intel on 11 November "
tags: ["Go", "Community"]
draft: true
---

Intel's Crescent Island silicon has been under active driver development for about a year now, and the Linux 7.5 cycle is adding the plumbing that turns "it works" into "we can actually run this in production" — thermal sensors, error logging, and telemetry.

## What happened

The latest `drm-xe-next` pull request submitted to DRM-Next carries a fresh batch of enablement work for Crescent Island, Intel's Xe3P-based AI accelerator hardware now known as the Intel GPU D Series. Intel software engineers began pushing Crescent Island driver patches weeks after Intel announced the hardware last October, and the work has continued since. Linux 7.5 will be the first stable kernel series of 2027, and it is picking up another layer of support for the D Series.

## Why it matters

None of the changes in this pull request are about rendering performance. They are the observability and reliability features that server and AI deployments depend on:

- Temperature sensor handling for the Xe hardware monitoring (HWMON) code
- Platform-reported VRAM thermal channels
- PCIe and memory controller temperature support
- Additional sensor work
- Common Platform Error Record (CPER) logging support for RAS errors
- OOBMSM telemetry "OCode" late binding support
- Handling for memory double-bit ECC errors

That list maps directly onto fleet management. HWMON exposure means the card's temperatures show up through the standard Linux hardware-monitoring path instead of being a black box. CPER logging and double-bit ECC handling matter because uncorrectable memory errors and RAS events are exactly the failures that take a node out of service — and that you only notice if the kernel recorded them. OOBMSM telemetry support points at out-of-band management, which is how datacenter hardware gets monitored when the OS itself is not the primary interface.

For the Xe driver as a whole, this is the pattern you would expect a year into development: core bring-up first, then the sensor, RAS, and management layers that make the hardware deployable.

## Following the work yourself

If you keep a local kernel tree, the Xe driver history is the easiest way to watch this land incrementally:

```shell
# Search a local kernel tree for the Crescent Island / D Series work
git log --oneline -i --grep='crescent island'
git log --oneline -i --grep='oobmsm\|oob msm'
git log --oneline -i --grep='hwmon\|hwmon' -- drivers/gpu/drm/xe

# Watch what is accumulating on the Xe driver for the 7.5 cycle
git log --oneline --no-merges -- drivers/gpu/drm/xe | head -n 40
```

Once the pull request is merged into DRM-Next and picked up by the mainline tree, the same commits show up under `drivers/gpu/drm/xe`, and the HWMON entries become visible through the standard sysfs `hwmon` interface rather than driver-specific tooling.

## Timeline at a glance

- **October (last year):** Intel announces Crescent Island; driver patch work starts weeks later.
- **Now:** The drm-xe-next branch continues to accumulate enablement for the Intel GPU D Series.
- **Linux 7.5:** First stable kernel series of 2027, carrying the HWMON, CPER/RAS, ECC, and OOBMSM telemetry additions.

More detail on these additions and the other Xe driver changes building up for Linux 7.5 is available in the pull request itself, as covered by Michael Larabel on Phoronix.

Source: [Read the full article](https://www.phoronix.com/news/More-Intel-D-Series-Linux-7.5)

---

**Source:** [Intel Continues Enabling The GPU D-Series 'Crescent Island' Driver Support For Linux 7.5](https://www.phoronix.com/news/More-Intel-D-Series-Linux-7.5)
