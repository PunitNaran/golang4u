---
title: "Linux 7.4-rc2 Released With FAT32 Optimization, AMDGPU HDMI 2.2 Improvement"
date: 2026-11-09T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.4-rc2 Released With FAT32 Optimization, AMDGPU HDMI 2.2 Improvement Written by Michael Larabel in Linux Kernel on 8 November 2026 at 07:48 PM "
tags: ["Go", "Community"]
draft: true
---

Linus Torvalds has tagged the second weekly release candidate of Linux 7.4, and like its predecessor before it, this one carries the fingerprints of the AI era: a large share of the changes are fixes for bugs that AI-assisted reporting and patch generation have surfaced. Linux 7.4 is still aiming for a stable release around the end of December.

## What happened

Linux 7.4-rc2 was released on 8 November 2026, bundling bug fixes and other changes that landed after the 7.4 merge window closed. Torvalds described it himself as "a big -rc2 to go with the largest ever -rc1" — but with an important caveat: the diffstat is inflated by automated cleanup, not by churn in the actual code.

A large portion of the changes are coccinelle updates that Torvalds received during the merge window but deliberately deferred to -rc2 because he was traveling. Those scripted edits are mostly one- and two-liners, spread thinly across thousands of files, which makes the diffstat look alarming until you filter the noise out.

```text
diffstat shape (scripted coccinelle noise masked out):

  ~1/3  drivers      (gpu, networking, sound account for most; a bit of everything)
  ~1/3  networking + bpf
  ~1/3  the rest     (mostly filesystems, mm, arch updates)
```

## Why it matters

Two themes stand out for anyone running or developing on Linux.

First, memory management got attention. The release includes "numerous fixes for nasty long standing bugs" in the core mm code. Long-lived bugs in the memory management subsystem are the kind that tend to show up as rare, hard-to-reproduce faults in unrelated workloads, so cleanup here has an outsized effect on general reliability.

Second, the release contains a meaningful batch of AMD graphics work, plus a filesystem optimization that matters for embedded and removable media users:

- **FAT32 optimization** — a significant improvement, particularly for synchronous mounts, where FAT32 has historically been a weak spot.
- **AMD PerfOpt adjustments** — refinements to the performance optimization feature that helps Radeon integrated GPU performance.
- **AMDGPU HDMI 2.2 FRL fixes** — driver corrections around Fixed Rate Link for HDMI 2.2 displays.
- **BHI mitigation selection fix** — faulty Branch History Injection mitigation selection for certain kernel configurations has been corrected.
- **Routine bug fixes** — the usual assortment rounding out the release.

## The AI patch flood, and a possible turning point

Torvalds is blunt about how much of the release is AI-driven: "yes, much of this was driven by various AI fixes. I think I'll stop repeating that, and we can just take it for granted."

The more interesting observation is his note that the dynamic may be starting to shift. On the BPF side, Alexei Starovoitov reportedly claims that fixes are now arriving faster than new bug reports. Torvalds calls that "lovely if true," while cautioning that most other subsystems haven't reached that point yet — though it's at least a sign the tide may be turning. "Don't hold your breath, but maybe cross your fingers we'll be getting there in the not entirely distant future," he wrote, closing with the standard ask: keep testing.

For developers, -rc2 is the point in the cycle where regressions from the merge window get shaken out before the release becomes a stable target. The fact that a release candidate this far along is dominated by small, mechanical driver and subsystem fixes — rather than new features — is a good sign for how the rest of the 7.4 cycle is likely to go.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-rc2-Released)

---

**Source:** [Linux 7.4-rc2 Released With FAT32 Optimization, AMDGPU HDMI 2.2 Improvement](https://www.phoronix.com/news/Linux-7.4-rc2-Released)
