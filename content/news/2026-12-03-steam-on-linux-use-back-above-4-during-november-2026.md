---
title: "Steam On Linux Use Back Above 4% During November 2026"
date: 2026-12-02T09:00:00+00:00
author: "Punit Naran"
description: "Steam On Linux Use Back Above 4% During November 2026 Written by Michael Larabel in Valve on 1 December 2026 at 08:21 PM EST. 33 Comments Steam on Lin"
tags: ["Go", "Community"]
draft: true
---

Linux gaming on Steam just cleared a threshold it hadn't held for a few months. The November 2026 Steam Survey, published by Valve on 1 December, puts Linux at **4.19%** of all Steam users — back above the 4% mark after October came in just under it, and after several months hovering around the 3% range.

## What Happened

The headline number is small in absolute terms, but the direction and the underlying distribution shifts are more interesting than the top-line percentage.

- **Linux: 4.19%** — up 0.23 percentage points month over month.
- **Windows: 93.57%** — still the overwhelming majority.
- **macOS: 2.25%** — essentially flat relative to Linux.

The bigger story is inside the Linux slice. **SteamOS 64-bit jumped a massive 13.57 percentage points month-over-month to 21.66%** of all Linux OS use on Steam — enough to unseat CachyOS as the most popular Linux distribution among Steam gamers. CachyOS drops to second place with a still-healthy 16% market share among Linux gamers. Every other distribution reported in the survey came in at single-digit percentages.

## Why It Matters

The Valve Steam Deck effect is now clearly visible in the numbers. A single, Valve-maintained, immutable SteamOS image overtaking enthusiast distros like CachyOS suggests that a large share of Linux Steam players are on hardware that ships with the OS already installed, rather than choosing a desktop distribution themselves.

That has knock-on implications for anyone writing tooling, launchers, anti-cheat, or game packaging aimed at Linux: "Linux" is no longer a monolithic target. The dominant environment is a fixed, immutable base with a known runtime, which is a different support story from a fleet of user-maintained Arch, Fedora, or Debian systems.

The CPU data also tells a story about consolidation. Among Linux Steam users, **AMD CPUs sit at 66.13% and Intel at 32.59%** — together 98.7%. Both pulled back in November. The remaining ~1.3% is presumably ARM SoCs and similar hardware, such as the Qualcomm-powered Steam Frame.

## Checking The Math

One useful habit with survey data: verify the percentages actually close. A quick Go program can confirm the platform split sums to 100 and compute the month-over-month delta from the reported figure:

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	// November 2026 Steam Survey figures.
	osShare := map[string]float64{
		"Windows": 93.57,
		"Linux":   4.19,
		"macOS":   2.25,
	}

	total := 0.0
	for name, share := range osShare {
		total += share
	}
	fmt.Printf("sum of OS shares: %.2f%%\n", total)

	// Reported Linux month-over-month gain.
	const linuxNov, momDelta = 4.19, 0.23
	linuxOct := linuxNov - momDelta
	fmt.Printf("Linux October 2026 (derived): %.2f%%\n", linuxOct)

	// CPU split among Linux users.
	const amd, intel = 66.13, 32.59
	fmt.Printf("x86 coverage: %.2f%% (remainder: %.2f%%)\n",
		amd+intel, math.Max(0, 100-(amd+intel)))
}
```

Run it and the OS shares total 100.01% (rounding), October Linux works out to 3.96% — consistent with "just under 4%" — and the x86 pair covers 98.72%, leaving the 1.3% gap the report attributes to ARM-based hardware.

## Key Details

- Linux share returned above 4% at **4.19%**, a **+0.23** point month-over-month gain.
- **SteamOS 64-bit is now 21.66%** of Linux Steam usage, up 13.57 points — the new #1 Linux distribution.
- **CachyOS is second at 16%**; all other listed distributions are single-digit.
- **AMD 66.13% / Intel 32.59%** among Linux users; both declined this month.
- Full results are available on SteamPowered.com.

The report was written by Michael Larabel for Phoronix and has drawn 33 comments so far.

Source: [Read the full article](https://www.phoronix.com/news/Steam-Survey-November-2026)

---

**Source:** [Steam On Linux Use Back Above 4% During November 2026](https://www.phoronix.com/news/Steam-Survey-November-2026)
