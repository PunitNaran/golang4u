---
title: "Intel Brings RPL-M/RPL-P SoundWire To Upstream Linux For Raptor Lake Powered Automobiles"
date: 2026-11-03T09:00:00+00:00
author: "Punit Naran"
description: "Intel Brings RPL-M/RPL-P SoundWire To Upstream Linux For Raptor Lake Powered Automobiles Written by Michael Larabel in Intel on 2 November 2026 at 08:"
tags: ["Go", "Community"]
draft: true
---

Intel is quietly doing some of the most interesting mainline work for automotive Linux, and its latest SoundWire patches for Raptor Lake are a case in point. After years of keeping vehicle-specific audio support in downstream kernel trees, Intel is finally pushing Raptor Lake's SoundWire support into the upstream Intel AVS driver.

## What happened

Intel posted a patch series that brings SoundWire support in the upstream Intel AVS driver for Raptor Lake. Specifically, the series adds support for Raptor Lake P (RPL-P) and Raptor Lake M (RPL-M) platforms, which use SoundWire for audio streaming in automotive designs.

The patch series spells out the intent plainly:

```
The RaptorLake-P and RaptorLake-M based platform used in Automotive
area do utilize SoundWire for streaming audio. This patchset brings
such support to the public domain.
```

The series is currently out for review. Intel's SoundWire work isn't new, but it is notable to see Raptor Lake improvements landing in 2026 — work that will then roll into a 2027 Linux kernel release.

## Why it matters

Intel's automotive play centers on "Malibou Lake", a first-generation Software Defined Vehicle (SDV) platform built on Raptor Lake SoCs. Malibou Lake targets in-vehicle computing, digital cockpits, and camera processing, and Intel plans to follow it with further automotive platforms based on Raptor Lake and Nova Lake.

That matters for mainline Linux because of what came before. Intel has largely relied on downstream kernel flavors for its automotive work, which means vehicle audio stacks have lived outside the kernel that most distributions ship. The patch series notes this is the first time this Raptor Lake SoundWire work is being brought to the "public domain" — a meaningful shift for anyone who wants a stock kernel handling in-vehicle audio rather than a vendor tree.

SoundWire is also the plumbing between the SoC and the audio codecs in these systems. Without driver support upstream, automotive Linux builds get a platform where audio simply isn't wired up. Getting it into the AVS driver means the same kernel that runs on a laptop or server can also drive Raptor Lake M/P in a car.

## Key details

- **Platforms covered:** Raptor Lake P and Raptor Lake M, both used in the automotive segment.
- **Driver:** The upstream Intel AVS driver, which gains SoundWire support for these platforms.
- **Use case:** Audio streaming, which is what SoundWire is used for on Raptor Lake M/P in automotive.
- **Product context:** Intel's Malibou Lake SDV platform uses Raptor Lake SoCs for in-vehicle computing, digital cockpits, and camera processing.
- **Future platforms:** Malibou Lake will be followed by Raptor Lake– and Nova Lake–based automotive platforms.
- **Upstream history:** Previously handled via downstream kernel flavors; this series is described as the first move to bring the work to the public domain.
- **Status:** Patch series posted and open for review, with expectations of landing in a 2027 kernel.

For anyone tracking software defined vehicle efforts in Linux, the pattern worth watching is Intel moving automotive enablement from vendor trees into mainline. More of that work heading upstream would be a welcome development.

Source: [Read the full article](https://www.phoronix.com/news/Intel-SoundWire-Raptor-Lake)

---

**Source:** [Intel Brings RPL-M/RPL-P SoundWire To Upstream Linux For Raptor Lake Powered Automobiles](https://www.phoronix.com/news/Intel-SoundWire-Raptor-Lake)
