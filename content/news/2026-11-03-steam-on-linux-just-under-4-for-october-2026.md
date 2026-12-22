---
title: "Steam On Linux Just Under 4% For October 2026"
date: 2026-11-02T09:00:00+00:00
author: "Punit Naran"
description: "Steam On Linux Just Under 4% For October 2026 Written by Michael Larabel in Valve on 1 November 2026 at 08:47 PM EST. 16 Comments Valve just published"
tags: ["Go", "Community"]
draft: true
---

Linux gaming on Steam inched back up in October 2026, landing at 3.95% of Steam users — a modest gain, but a sharp contrast to the alarming numbers reported for September.

## What happened

Valve published its October 2026 Steam Survey this week, and Linux came in at **3.95%**, up 0.05 percentage points from the revised September figure of 3.9%. macOS held at 2.35%, while Windows remained overwhelmingly dominant at 93.7%.

That's a very different story from the original September numbers, which showed Linux collapsing to 3.05% — an 0.85% drop from August. Valve revised September back up to 3.9%, which puts October's uptick in context: Linux didn't rebound so much as return to where it already was.

## Why it matters

The September scare was a useful reminder that raw month-to-month Steam Survey deltas can be misleading. At the time, the drop was closely associated with a strong shift in Simplified Chinese use among survey respondents. When that kind of regional skew hits the survey, Windows typically sees large upward swings at the direct expense of Linux's share — not because Linux users went anywhere, but because the respondent pool changed.

So October's 3.95% is best read as stabilization rather than a growth spurt. Still, it keeps Linux hovering just shy of 4% for a second straight month after revised figures, which is the plateau Valve's Linux team has been working to break.

For perspective: this time last year, in October 2025, the Linux community was celebrating Steam on Linux finally cracking 3% for the first time. Crossing that threshold twelve months ago, and now sitting under 4%, the pace of growth has clearly not been linear.

## Key details from the October survey

- **Linux:** 3.95% (up 0.05% month-over-month)
- **macOS:** 2.35%
- **Windows:** 93.7%
- **CachyOS:** 16.3% — the most popular Linux distribution among Steam users, and Arch-based to boot
- **SteamOS:** 13.89% — second place, notably outpaced by CachyOS
- **AMD CPUs:** just under 70% of Linux Steam users, driven in part by the Steam Deck and Steam Machine shipping with custom AMD SoCs

CachyOS's lead over SteamOS is the most interesting distribution-level takeaway here. A community-driven Arch-based distro pulling nearly a sixth of Linux Steam users, ahead of Valve's own platform, says something about the appetite among enthusiast Linux gamers for rolling-release, bleeding-edge stacks.

The AMD figure is worth reading carefully too. Just under 70% reflects both desktop hardware choices and the installed base of Valve's own AMD-powered handheld and console hardware — those numbers can't be cleanly separated from the survey data.

## The numbers at a glance

If you want to sanity-check the reported shares yourself, here's a small Go program that formats them:

```go
package main

import "fmt"

func main() {
	// Figures as reported in Valve's October 2026 Steam Survey.
	platforms := []struct {
		name  string
		share float64
	}{
		{"Windows", 93.7},
		{"Linux", 3.95},
		{"macOS", 2.35},
	}

	for _, p := range platforms {
		fmt.Printf("%-8s %6.2f%%\n", p.name, p.share)
	}
}
```

Output:

```text
Windows   93.70%
Linux      3.95%
macOS      2.35%
```

The full October 2026 Steam Survey results — including hardware, OS, and distribution breakdowns — are available at SteamPowered.com.

Source: [Read the full article](https://www.phoronix.com/news/Steam-Survey-October-2026)

---

**Source:** [Steam On Linux Just Under 4% For October 2026](https://www.phoronix.com/news/Steam-Survey-October-2026)
