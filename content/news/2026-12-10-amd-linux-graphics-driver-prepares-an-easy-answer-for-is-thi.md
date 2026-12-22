---
title: "AMD Linux Graphics Driver Prepares An Easy Answer For 'Is This An APU?'"
date: 2026-12-09T09:00:00+00:00
author: "Punit Naran"
description: "AMD Linux Graphics Driver Prepares An Easy Answer For &quot;Is This An APU?&quot; Written by Michael Larabel in Radeon on 8 December 2026 at 08:52 PM "
tags: ["Go", "Community"]
draft: true
---

AMD's kernel graphics driver has carried an `AMD_IS_APU` flag for years, but until now there was no simple way for a shell script to read it. A patch posted on 8 December 2026 finally exposes that flag through sysfs, turning a multi-step detection routine into a single file read.

## What happened

AMD Linux engineer Mario Limonciello has posted a patch for the AMDGPU kernel driver that exposes an `apu` file under the DRM sysfs interface. The file holds a single value: `1` means the GPU in use is an APU (integrated graphics), `0` means it's a discrete card.

The request came from Krzysztof Wilczyński, who leads the kernel efforts for the Omarchy Linux distribution. The patch is currently out for review on the amd-gfx mailing list.

## Why it matters

Before this patch, there was no straightforward way for a simple Linux script to answer "is this an APU?" The usual workarounds were non-trivial: parsing PCI device IDs, matching model name strings against a list, or other heuristics that break whenever new silicon ships.

The information already existed in the driver. AMDGPU tracks an `AMD_IS_APU` flag internally. User-space software that talks to the AMDGPU ioctls could query it, but that's a heavyweight path for what amounts to a boolean. A shell script, a packaging post-install hook, or a systemd unit that wants to branch on "integrated vs. discrete" had nothing cheap to read.

Sysfs is the natural home for that kind of question, and this patch puts it there.

## Key details

- The new sysfs file is named `apu` and lives under the DRM device sysfs entries.
- `1` indicates an APU / integrated GPU; `0` indicates a discrete GPU.
- It exposes the driver's existing `AMD_IS_APU` flag rather than adding new detection logic.
- Patch author: Mario Limonciello (AMD).
- Requested by: Krzysztof Wilczyński (Omarchy Linux).
- Review status: open on the amd-gfx mailing list as of 8 December 2026.
- Timing: it arrived late in the cycle, so it may miss Linux 7.5 and land in 7.6 or later.

## What the query looks like

Once merged, the check for a script is a single read of the flag file rather than a device-ID lookup:

```sh
# "1" = APU / integrated graphics, "0" = discrete GPU
read -r apu < /sys/class/drm/card*/device/apu
[ "$apu" = "1" ] && echo "running on an APU"
```

Note that the exact sysfs path depends on the DRM device naming in place on the system; the source material describes the file as being exposed under the DRM sysfs without spelling out a fixed path, so scripts should confirm the location against the merged kernel.

## What's next

The main open question is timing. With the 2026 year essentially over, squeezing the change into v7.5 is unlikely, making v7.6+ the more probable landing spot.

The other is precedent. If AMDGPU ships this, other drivers face a natural expectation to match it. Intel graphics is the obvious candidate — if it adopted the same `apu` sysfs reporting, distribution tooling could branch on integrated versus discrete graphics without caring which vendor's GPU is installed. That consistency is arguably the bigger win than the patch itself.

Source: [Read the full article](https://www.phoronix.com/news/AMDGPU-Linux-sysfs-APU)

---

**Source:** [AMD Linux Graphics Driver Prepares An Easy Answer For 'Is This An APU?'](https://www.phoronix.com/news/AMDGPU-Linux-sysfs-APU)
