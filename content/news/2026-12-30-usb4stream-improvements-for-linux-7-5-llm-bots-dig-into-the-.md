---
title: "USB4STREAM Improvements For Linux 7.5, LLM Bots Dig Into The 'Gadget Driver Mess'"
date: 2026-12-29T09:00:00+00:00
author: "Punit Naran"
description: "Along with the unusual staging pull request for Linux 7.5 given its uncertainty moving forward, Greg Kroah-Hartman also today submitted all of the USB/Thunderbolt updates for this "
tags: ["Go", "Community"]
draft: true
---

Greg Kroah-Hartman's latest USB/Thunderbolt pull request for Linux 7.5 has a headline that reads like something out of a science fiction novel: AI/LLM bots are now wading into the kernel's USB gadget driver code, and the maintainer is documenting what they find — for better and worse.

## What happened

Alongside an unusual staging pull request for Linux 7.5 (itself uncertain in terms of what it will carry), Greg KH submitted the full set of USB and Thunderbolt updates for the next kernel version. In his summary he calls it "the big set of USB and Thunderbolt driver changes for 7.5-rc1," and notes that it now includes work driven by LLM bots pointing at what he bluntly calls "the gadget driver mess we have, with semi-reasonable results."

The gadget subsystem is the side of USB that lets a Linux system act as a USB *peripheral* rather than a host — USB-to-Ethernet adapters, file transfer solutions, emulated keyboard/mouse support, serial consoles, and similar tricks all live there. It's a sprawling, historically messy corner of the tree, which is part of why it has become a target for automated analysis.

Greg's framing is pragmatic: he says the noise from LLM-driven exploration may "soon settle down," possibly helping flush out older drivers that no one maintains because no one needs them anymore — noting that Android moved off to the "modern" gadget API years ago.

## Why it matters

Two things stand out for anyone actually running Linux on recent hardware:

- **USB4STREAM is real progress, not just churn.** Intel's ongoing work on USB4STREAM enables PC-to-PC transfers over USB4/Thunderbolt, and Linux 7.5 introduces the USB4STREAM coupling feature. Thunderbolt also picks up "lots of DMA tunnel fixups," which Greg expects should improve behavior across a wider range of systems.
- **Type-C is the bulk of the pull.** Greg describes "lots and lots of typec driver fixes, additions, and updates" as the majority of the changes overall — driven by new hardware and by people "letting LLMs run loose on the complexity that is the typec API and hardware interfaces." The hope is more stability on unusual hardware.

## Key details from the 7.5 pull

- **USB gadget driver updates** — described by Greg as "so many of them," including "loads of reference counting 'fixes' for removal races." His assessment: it's "amazing that any of this seemed to work at all," because these were *theoretical* issues that existed for a long time without real-world reports, making them very low priority until now. Cleanup — including removing obsolete drivers — is explicitly deferred to future kernel releases.
- **USB serial drivers** — updates, fixes, and new device IDs.
- **USB misc drivers** — updates.
- **DWC3 and DWC2** — fixes and updates covering more hardware types.
- **Chipidea and cdns3** — driver updates.
- **USB host controllers** — minor updates and "fixes."
- **MUSB** — driver fixes.
- **USB storage** — "fixes" for purposefully malicious devices.
- **Miscellaneous** — cleanups, spelling changes, and other small tweaks across the USB driver tree.

If you want to poke at the tree yourself once you have a Linux 7.5-rc1 checkout, the changes are easy to trace:

```sh
# Narrow the noise down to the Thunderbolt/USB4STREAM work
git log --oneline --grep="usb4stream"
git log --oneline --grep="typec" | head -n 40
```

Greg notes all of these changes have been sitting in linux-next for a while. The one exception to a clean merge: there were merge conflicts, which he says he'll send separately from this pull request so the resolutions don't muddy the main set.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-USB)
