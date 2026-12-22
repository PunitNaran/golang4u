---
title: "AMDGPU Driver Seeing HDMI 2.2 FRL Fixes For Linux 7.4"
date: 2026-11-05T09:00:00+00:00
author: "Punit Naran"
description: "AMDGPU Driver Seeing HDMI 2.2 FRL Fixes For Linux 7.4 Written by Michael Larabel in Radeon on 5 November 2026 at 05:07 PM EST. 16 Comments With Linux "
tags: ["Go", "Community"]
draft: true
---

Linux users chasing high-refresh-rate displays on AMD hardware are about to get a meaningful bump. A pull request sent to the DRM fixes tree this week carries HDMI 2.2 Fixed Rate Link (FRL) corrections for the AMDGPU driver, landing in time for Linux 7.4.

## What happened

With Linux 7.4, AMDGPU enables HDMI 2.1 FRL functionality by default, which is what makes higher refresh rates and higher resolutions possible over HDMI in the first place. That default flip arrived alongside HDMI FreeSync/VRR and ALLM support also making it into 7.4.

Now the work continues upstream. AMD engineer Fangzhi Zuo submitted a batch of AMDGPU fixes for Linux 7.4 covering UALink, GPU reset, SR-IOV, DCN, FreeSync/VRR, and assorted miscellany. The standout item is the HDMI 2.2 FRL support.

The problem is straightforward: the driver's EDID handling stops at the HDMI 2.1 ceiling of 12 Gbps per lane. When a display advertises an HDMI 2.2 FRL rate, the driver doesn't recognize it — and treats the sink as having no FRL support at all. The link then trains far below what the display can actually handle.

Zuo describes the HDMI 2.2 spec as defining three new FRL rates:

```text
HDMI 2.1 ceiling:   12 Gbps per lane

HDMI 2.2 additions (per lane, over 4 lanes):
  16 Gbps  ->  Max_FRL_Rate 7
  20 Gbps  ->  Max_FRL_Rate 8
  24 Gbps  ->  Max_FRL_Rate 9
```

In the HF-SCDB, those correspond to Max_FRL_Rate values 7, 8 and 9.

## The fix

The pull request splits the work into two patches:

- **Patch 1** teaches the DRM EDID parser to decode the three new HDMI 2.2 rates.
- **Patch 2** maps those rates back to the FRL rate index used by DC in `amdgpu_dm`, and extends the KUnit test coverage to match.

That separation matters — parsing the EDID block is a DRM-core concern, while the rate index mapping is AMDGPU display-manager territory. Getting both right is what turns "sink reports HDMI 2.2" into "link actually trains at HDMI 2.2."

## Why it matters

If you own a monitor or TV with HDMI 2.2 input, this is the difference between a working link and a silently downgraded one. A display advertising 16, 20 or 24 Gbps per lane has been landing in the same bucket as a display with no FRL support whatsoever. That means falling back to whatever lower signaling mode works, and losing out on the bandwidth that made you buy the panel — higher refresh rates and higher resolutions included.

It also builds directly on the HDMI 2.1 FRL default enablement already queued for 7.4. Turning FRL on by default only helps if the rate negotiation handles what modern sinks advertise; otherwise the default is on but the link still underperforms. With FreeSync/VRR and ALLM in the same release, 7.4 is shaping up to be the version where AMD's HDMI story on Linux stops lagging the spec.

## Timing

The HDMI 2.2 FRL work is part of a pull request sent to the DRM fixes area. If things go as planned, this week's DRM fixes pull goes to Linus Torvalds within the next day or two and gets incorporated into Sunday's Linux 7.4-rc2 release.

That's a quick turnaround for display-path changes, but the patch is narrowly scoped — EDID parsing plus rate mapping — and the added KUnit coverage gives it a safety net that display code often lacks.

## The rest of the batch

The same pull request carries fixes across several AMDGPU subsystems heading into 7.4:

- UALink
- GPU reset
- SR-IOV
- DCN (display core next)
- FreeSync/VRR
- Various other scattered fixes

Nothing flashy, but these are the kinds of changes that keep the driver stable on servers running SR-IOV and on desktops relying on variable refresh.

Source: [Read the full article](https://www.phoronix.com/news/AMDGPU-HDMI-2.2-FRL-Fixes)

---

**Source:** [AMDGPU Driver Seeing HDMI 2.2 FRL Fixes For Linux 7.4](https://www.phoronix.com/news/AMDGPU-HDMI-2.2-FRL-Fixes)
