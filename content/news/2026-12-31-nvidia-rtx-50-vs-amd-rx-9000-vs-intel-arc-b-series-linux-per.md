---
title: "NVIDIA RTX 50 vs. AMD RX 9000 vs. Intel Arc B-Series Linux Performance For EOY2026"
date: 2026-12-29T09:00:00+00:00
author: "Punit Naran"
description: "For those wondering how the latest NVIDIA GeForce RTX 50, AMD Radeon RX 9000 series, and Intel Arc Battlemage graphics cards are competing under Linux with the very latest drivers,"
tags: ["Go", "Community"]
draft: true
---

## A Year-End Linux GPU Showdown on CachyOS

Michael Larabel has published a 10-page end-of-year Linux graphics comparison pitting NVIDIA's GeForce RTX 50 series against AMD's Radeon RX 9000 series and Intel's Arc Battlemage cards — all tested on Linux with the newest available driver stacks. With Mesa, the kernel, and Intel's Arc compiler all having moved recently, the timing makes this one of the more useful snapshots of where open and proprietary Linux graphics stacks actually stand today.

## What Happened

The testing ran atop **CachyOS Linux** with the **Linux 7.3 kernel**, the latest as of testing. Mesa 26.3.3 supplied OpenGL and Vulkan support for the AMD Radeon and Intel Arc cards, while ROCm and Intel Compute Runtime provided the respective GPU compute stacks. NVIDIA's GeForce RTX 50 Blackwell cards were tested with the **NVIDIA 620.85.02** Linux driver stack.

Eleven cards were in the mix:

- Intel Arc B570, Arc B580, and Arc Pro B70
- Radeon RX 9060 XT, RX 9070, RX 9070 GRE, and RX 9070 XT
- GeForce RTX 5060 Ti, RTX 5070, RTX 5080, and RTX 5090

Beyond raw throughput, the review measured **GPU power consumption and performance-per-watt** — a metric that matters far more on a desktop than a spec sheet does.

## Why It Matters

Larabel calls it "a great time for running some fresh Linux graphics card benchmarks," and the reason is the software side of the equation. Recent Linux graphics driver improvements — notably Intel Arc B-Series now using the **Jay compiler** — have shifted the ground under these comparisons. Anyone who wrote off Intel's Linux graphics story a year ago is working from stale assumptions.

For developers, the practical stakes are real. The test list includes OpenCL benchmarks and **Lemonade / llama.cpp Vulkan AI** workloads, which is exactly the territory Go developers touch when running local inference against models during development. Which stack gives you the best frames-per-second *and* the lowest wall draw on Vulkan-backed AI workloads is no longer an academic question.

## What Was Tested

The 10 pages break down as follows:

- 3DMark Wild Life + GPUScore Breaking Limit
- GravityMark Vulkan Ray-Tracing
- Unigine Superposition
- Cyberpunk 2077
- DiRT Rally 2.0 + HITMAN + RTIV
- YQuake2 + ParaView
- OpenCL benchmarks
- Lemonade / llama.cpp Vulkan AI
- Additional Lemonade AI benchmarks

That's a broad sweep: synthetic APIs, Vulkan ray tracing, three or four real games, compute, and AI inference. The full results — the actual numbers — live in the Phoronix review itself; the article's first page covers the introduction and test configuration.

## Verify Your Own Stack First

Before you compare your numbers against anyone's, confirm you're actually on the same drivers. Mismatched Mesa or NVIDIA versions are the single biggest source of bogus Linux GPU comparisons.

```bash
# Kernel version
uname -r

# OpenGL / Vulkan driver stack (AMD and Intel via Mesa)
glxinfo -B | grep -E 'OpenGL renderer|OpenGL version|OpenGL core profile version'
vulkaninfo --summary

# NVIDIA driver version and detected GPUs
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
```

If you want to sanity-check your own performance-per-watt figures from benchmark logs, this is the whole calculation:

```go
package main

import "fmt"

// PerfPerWatt returns performance per watt given a measured score and
// measured average board power draw in watts.
func PerfPerWatt(score, watts float64) float64 {
	if watts <= 0 {
		return 0
	}
	return score / watts
}

func main() {
	// Substitute your own measured values here.
	score, watts := 12000.0, 180.0
	fmt.Printf("%.1f perf/W\n", PerfPerWatt(score, watts))
}
```

The article closed with 36 comments at publication, so the discussion thread is worth a read alongside the results.

Source: [Read the full article](https://www.phoronix.com/review/linux-graphics-eoy2026)
