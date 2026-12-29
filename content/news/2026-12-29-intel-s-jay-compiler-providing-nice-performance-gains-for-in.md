---
title: "Intel's Jay Compiler Providing Nice Performance Gains For Intel Gaming / AI / Graphics On Linux"
date: 2026-12-27T09:00:00+00:00
author: "Punit Naran"
description: "Intel's Jay shader compiler within Mesa has come together quite nicely this year as a replacement to their older 'BRW' shader compiler code. With this quarter's Mesa 26.3 release, "
tags: ["Go", "Community"]
draft: true
---

Intel's Jay shader compiler has spent 2026 coming together nicely, and with Mesa 26.3 it just became the default path for modern Intel graphics on Linux. Phoronix's Michael Larabel ran the numbers over the holidays, and the results back up the claim that Jay is a meaningful step forward from the older BRW code.

## What Happened

Jay is the successor to Intel's long-standing "BRW" shader compiler inside Mesa. Starting with the Mesa 26.3 release, Jay is enabled by default for Intel Xe2 and newer graphics hardware, covering Battlemage, Lunar Lake, and Panther Lake. The compiler is wired into both ends of Intel's Linux graphics stack — the ANV Vulkan driver and the Iris Gallium3D driver — so both OpenGL and Vulkan workloads go through the new code by default.

Larabel benchmarked the change on two configurations: an Intel Arc Pro B70 Battlemage discrete card running CachyOS with the Mesa 26.3 graphics stack, and Intel Xe3 Panther Lake integrated graphics. The comparison measured Jay against the older BRW shader compiler.

## Why It Matters

Shader compilation sits directly in the path of every frame rendered on Linux. Replacing a compiler that has carried Intel's drivers for years is not a cosmetic change — it affects gaming performance, compute workloads, and the efficiency of the driver stack as a whole.

Two things make this land well:

- **It's default-on, not opt-in.** Users on Mesa 26.3 with Battlemage or newer hardware get Jay without touching a configuration file or environment variable.
- **It covers AI and compute, not just games.** The benchmark suite spans Vulkan-based inference workloads via Lemonade with llama.cpp, alongside ParaView for compute-oriented graphics. That's a good signal that the gains aren't limited to frame rates.

If you're on Lunar Lake, Battlemage, or Panther Lake and running Mesa 26.3, this is effectively a free performance uplift on Linux.

## Key Details

- Jay replaces the older BRW shader compiler in Mesa.
- Enabled by default in Mesa 26.3 for Intel Xe2 and newer hardware.
- Used by both the ANV Vulkan driver and the Iris Gallium3D driver.
- A fallback to BRW remains available via the `anv_disable_jay` environment variable — useful for A/B testing or bisecting a regression.
- Benchmarked on Intel Arc Pro B70 (Battlemage, CachyOS) and Panther Lake Xe3 integrated graphics.

## Testing It Yourself

The simplest way to compare the two compilers on your own system is to run a workload with Jay enabled, then again with the fallback flag set:

```shell
# Default: Jay shader compiler (Mesa 26.3, Xe2 and newer)
# Record your baseline first.

# Fall back to the legacy BRW shader compiler for comparison.
export anv_disable_jay=true
your_vulkan_or_glx_benchmark_here

unset anv_disable_jay
```

Because the toggle is a single environment variable rather than a rebuild, swapping between the two compilers is cheap enough to do on real workloads. That's the practical advantage over the multi-page Phoronix numbers: your silicon, your driver stack, your scene.

The full review covers six pages of results, including 3DMark, GPUScore, and GravityMark; Cyberpunk 2077, DiRT Rally 2.0, and HITMAN; YQuake2 and ParaView; Lemonade with llama.cpp Vulkan performance; and a dedicated set of Intel Xe3 Panther Lake benchmarks.

Source: [Read the full article](https://www.phoronix.com/review/intel-jay-linux)
