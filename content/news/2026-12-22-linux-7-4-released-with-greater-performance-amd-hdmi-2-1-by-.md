---
title: "Linux 7.4 Released With Greater Performance, AMD HDMI 2.1 By Default & New Hardware"
date: 2026-12-20T09:00:00+00:00
author: "Punit Naran"
description: "As anticipated, the Linux 7.4 stable kernel is out today as the final kernel release of 2026. The 2026 LTS kernel version has yet to be officially declared as what is typically the"
tags: ["Go", "Community"]
draft: true
---

Linux 7.4 is out, and it lands as the final kernel release of 2026. For anyone who spends their day on Linux — whether that's a laptop, a homelab, or a fleet of servers serving Go binaries — this release stacks up a mix of measurable performance work, new driver enablement, and hardware support that hasn't been in the mainline before.

## What happened

As anticipated, the Linux 7.4 stable kernel was released on 20 December 2026, announced by Michael Larabel on Phoronix. It closes out the calendar year, though the 2026 LTS designation hasn't been formally declared. Greg KH previously suggested Linux 7.3 would likely be the LTS version, which would make 7.4 a conventional feature-and-fix release rather than a long-term support branch.

The release is particularly notable for AMD users: AMDGPU now ships with HDMI 2.1 support enabled by default, and AMD PerfOpt lands to improve AMD APU performance. Driver enablement work also continues around upcoming Zen 6 Ryzen client platforms.

Beyond AMD, Linux 7.4 carries initial support for Apple M4 and A18 Pro SoCs. As with the earlier M3 support, this isn't end-user usable yet — it only gets you to a console, which exists to foster future development work.

## Why it matters

The headline here is performance rather than any single feature. Linux 7.4 picks up optimizations across the stack, ranging from Btrfs improvements to CPU scheduler enhancements. Comparing LTS kernels from Linux 5.10 through 7.4, Phoronix reports a 24% geo mean improvement at 83% of the CPU power — a useful framing, since it's not just raw throughput but performance per watt that has moved.

That matters for Go workloads specifically because scheduler and power-efficiency changes affect everything running on the box. Faster context handling and better scheduling translate to lower latency under load and less thermal throttling on laptops and dense servers, regardless of what's compiled into the binary.

## Key details

- **Final 2026 kernel release**, published 20 December 2026; the LTS pick (likely 7.3 per Greg KH) hasn't been officially declared.
- **AMDGPU HDMI 2.1 support on by default**, plus AMD PerfOpt for improved AMD APU performance.
- **Ongoing Zen 6 enablement**, with driver work targeting upcoming AMD Ryzen client platforms.
- **Initial Apple M4 and A18 Pro SoC support** — console-boot only, aimed at seeding future development rather than daily use.
- **New hardware Device Trees**, including the initial one for the Steam VR headset and additional Snapdragon X2 laptop Device Trees.
- **Performance gains from Btrfs optimizations and CPU scheduler enhancements.**
- **5.10 → 7.4 LTS comparison: 24% geo mean improvement at 83% CPU power.**
- **A busy cycle**, driven substantially by AI/LLM-generated bug reports and patches.

The release also reflects a broader shift in how the kernel cycle is being staffed: Larabel notes Linux 7.4 remained a very busy kernel cycle driven by AI/LLM generated bug reports and patches, a workflow that has become a defining characteristic of recent development.

For the full list of changes, the Linux 7.4 feature overview goes deeper than the highlights above. The kernel is available now from kernel.org, and attention immediately shifts to the holiday Linux 7.5 merge window.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-Released)
