---
title: "Intel Announces Open-Source Texture Set Neural Compression 'TSNC'"
date: 2026-12-11T09:00:00+00:00
author: "Punit Naran"
description: "Intel Announces Open-Source Texture Set Neural Compression &quot;TSNC&quot; Written by Michael Larabel in Intel on 11 December 2026 at 03:45 PM EST. 4"
tags: ["Go", "Community"]
draft: true
---

Intel has released Texture Set Neural Compression, or TSNC, an open-source neural compression technology aimed squarely at the memory-hungry side of real-time rendering. The company framed the release as an early Christmas gift to developers, and the headline claim is aggressive: up to an 18x smaller memory footprint compared to the original uncompressed textures.

## What Happened

TSNC targets physically-based rendering materials — the texture sets that dominate asset budgets in modern games and real-time 3D applications. Rather than storing textures as raw pixel data, TSNC uses neural compression to shrink them while keeping them usable at render time. The technology ships as an SDK, with source code hosted on GitHub under an MIT license and full details available on Intel.com.

The announcement came from Michael Larabel on 11 December 2026, and the SDK is described as open-source and cross-platform — with an important practical caveat covered below.

## Why It Matters

Texture memory is one of the least glamorous but most consequential costs in real-time graphics. Every byte of texture data is paid for repeatedly: on disk, over the network during streaming, in VRAM, and again on every fetch across the GPU memory bus. Compressing that data well attacks all four simultaneously.

- **Storage** — smaller asset packs and build outputs.
- **Streaming** — less data crossing the wire at load time and during level transitions.
- **VRAM** — more headroom on the same card, or the ability to hit a given visual target on smaller GPUs.
- **Memory bandwidth** — reduced pressure on the GPU, which matters as much for integrated and mobile-class parts as it does for discrete cards.

The 18x figure is Intel's own claim rather than a benchmark result, so treat it as an upper bound for favorable material sets rather than a guaranteed average. As with any lossy or neural compression scheme, the meaningful question for a given project is visual fidelity at a given bitrate — something teams will need to measure against their own art pipelines.

There's also the licensing angle. An MIT-licensed neural compression stack means the decoder can be inspected, vendored, and shipped without royalty exposure, and it isn't locked to a single vendor's runtime.

## Key Details

**What's in the SDK:**

- Compression and decompression APIs
- An HLSL API for use in shader-based pipelines
- CLI tools for TSNC encode, decode, and dumping
- A GUI-based TSNC Editor application

**Platform and hardware support:**

```text
# TSNC support summary (as announced)
License:        MIT
Source:         GitHub + Intel.com
Cross-platform: yes (claimed)
Build scripts:  Microsoft Windows 11 only, for now
API target:     Direct3D 12-capable devices
Primary GPU:    Intel Arc B Series
Also supported: Intel Arc A-Series, AMD GPUs, NVIDIA GPUs
```

That build-script gap is the biggest practical limitation right now. Despite the cross-platform framing, the build tooling currently caters to Windows 11 and Direct3D 12-capable hardware, so Linux- and Vulkan-based workflows will need additional porting work before TSNC is drop-in usable there.

Intel Arc B Series is the main focus for the technology, but the company says most functionality also works on Arc A-Series cards as well as AMD and NVIDIA GPUs — which matters if you want to validate TSNC output across vendors rather than only on Intel silicon.

For teams evaluating it, the natural first step is running the CLI encode/decode tools over an existing texture set and comparing output size and visual quality against the current baseline before committing to pipeline changes.

Source: [Read the full article](https://www.phoronix.com/news/Intel-Texture-Set-Neural-TSNC)

---

**Source:** [Intel Announces Open-Source Texture Set Neural Compression 'TSNC'](https://www.phoronix.com/news/Intel-Texture-Set-Neural-TSNC)
