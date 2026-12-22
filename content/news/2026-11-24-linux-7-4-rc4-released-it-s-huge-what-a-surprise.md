---
title: "Linux 7.4-rc4 Released: 'It's Huge. What A Surprise.'"
date: 2026-11-22T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.4-rc4 Released: &quot;It&#039;s Huge. What A Surprise.&quot; Written by Michael Larabel in Linux Kernel on 22 November 2026 at 06:13 PM EST. 6"
tags: ["Go", "Community"]
draft: true
---

Linux 7.4-rc4 landed on Sunday, 22 November 2026, and it is not the quiet mid-cycle release you'd expect. "It's huge. What a surprise," said Linus Torvalds in the announcement — and by his own accounting, drivers account for roughly half of the diff.

## What Happened

Linux 7.4-rc4 is the newest weekly test candidate for the Linux 7.4 kernel, published by Torvalds as the cycle crosses the halfway mark of its release candidate process. The target remains a stable Linux 7.4 kernel by late December, which makes this the last major kernel release of 2026.

The 7.4 cycle has stayed unusually active, and the source of that activity is worth noting: the release is being fueled in large part by AI/LLM-generated bug reports and patches. That flow of reports is producing a steady stream of fixes, but it also lands in the maintainer queue as more diff to review each week.

## Why It Matters

A large -rc4 cuts both ways. On one hand, a big pile of small fixes spread across drivers, memory management, and filesystems means more of the kernel gets corrected before 7.4 ships. On the other hand, a wide diff at this stage is exactly what regression hunters want to see early, while there are still four release candidates left to bisect through.

Torvalds was candid that this isn't the shape he'd prefer:

> "Would I have loved to see a smaller rc? Sure. But those days are behind us, particularly with this very large 7.4 release. Please do keep testing, Linus"

## Key Details

Notable changes flagged in this week's batch:

- **NVMe namespaces can now be removed in parallel**, improving performance for that teardown path.
- **New CPU family/model IDs** were added for Intel **Razor Lake** and **Coral Rapids** processors, the first kernel-side recognition of those parts.
- **Drivers make up about half of the diff**, with GPU and networking showing up as usual, plus USB, IIO, NVMe, and sound.
- **The remainder is spread everywhere else**: core kernel, memory management, filesystems, networking, selftests, and architecture updates.
- A large volume of smaller bug fixes across the tree, per Torvalds' own description.

If you want to build or boot the candidate yourself, the tag lives in Torvalds' public tree:

```bash
git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux
git checkout v7.4-rc4
```

## What's Next

The remaining release candidates will continue toward the late-December 7.4 stable release. Given the size of this week's drop, anyone running -rc kernels on hardware that matters to them has a concrete reason to test now rather than wait for the final tag — bug reports generated or filed against these RCs are what shape the fixes landing in the next one.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-rc4-Released)

---

**Source:** [Linux 7.4-rc4 Released: 'It's Huge. What A Surprise.'](https://www.phoronix.com/news/Linux-7.4-rc4-Released)
