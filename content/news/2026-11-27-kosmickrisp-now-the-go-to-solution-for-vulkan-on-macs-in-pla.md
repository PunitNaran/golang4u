---
title: "KosmicKrisp Now The Go-To Solution For Vulkan On Macs In Place Of MoltenVK"
date: 2026-11-26T09:00:00+00:00
author: "Punit Naran"
description: "KosmicKrisp Now The Go-To Solution For Vulkan On Macs In Place Of MoltenVK Written by Michael Larabel in Mesa on 25 November 2026 at 08:39 PM EST. 10 "
tags: ["Go", "Community"]
draft: true
---

## Vulkan on Apple hardware has a new default: KosmicKrisp

For years, running Vulkan on a Mac meant routing through MoltenVK, a translation layer that has quietly carried the torch since Apple declined to implement Vulkan natively. That era is now formally closing. The Khronos Group has announced that the Vulkan Portability Initiative — and MoltenVK with it — has "done its job," with Mesa's KosmicKrisp, developed by LunarG, taking over as the go-to Vulkan implementation for modern Apple devices.

## What happened

KosmicKrisp has achieved Vulkan 1.4 conformance on Apple Silicon. With that milestone reached, Khronos is deprecating the Vulkan Portability Initiative, the umbrella effort that MoltenVK was built under. The provisional Vulkan extensions created specifically to make portability layers like MoltenVK possible are also no longer needed, since KosmicKrisp is a more robust, fully conformant Vulkan implementation rather than a partial one.

MoltenVK is now considered deprecated. It isn't going away in a breaking way: applications already shipping against it will keep working. Khronos laid this out in a blog post detailing the endorsement of LunarG's Mesa code and the effective sunset of MoltenVK.

## Why it matters

MoltenVK pioneered Vulkan on Apple platforms, but it was also the only layered implementation making use of those provisional portability extensions. Its deprecation means the extensions themselves are on the way out, simplifying the Vulkan specification rather than leaving a special-case branch maintained for one platform.

The practical shift for developers is a conformant Vulkan 1.4 target on Apple Silicon instead of a compatibility layer with a partial feature surface. That matters for anything doing graphics or compute work through Vulkan on modern Macs — engines, emulators, and GPU-compute tooling — because conformance implies predictable behavior against the spec rather than best-effort mapping onto Metal.

## Key details

- **KosmicKrisp** is built into **Mesa** and is developed by **LunarG**.
- It has reached **Vulkan 1.4 conformance** on **Apple Silicon**.
- It implements Vulkan **on top of Apple's Metal**, the same fundamental approach MoltenVK took.
- The **Vulkan Portability Initiative is deprecated**, along with the provisional portability extensions in the Vulkan spec.
- **MoltenVK is deprecated** but remains viable: existing shipped applications continue to work.
- **MoltenVK still covers older Intel-based Macs**, which KosmicKrisp has no support intentions for, as well as older macOS versions.
- **KosmicKrisp is macOS-only** for now; there is no iOS support, another area where MoltenVK had reach.

## Where the gaps remain

The transition isn't a clean sweep. If you need Vulkan on an Intel Mac or on an older macOS release, MoltenVK is still the option — KosmicKrisp has no stated intention to support those configurations. Likewise, iOS developers targeting Vulkan have no KosmicKrisp path yet.

For everyone else building on modern Apple Silicon Macs, the direction is now explicit: KosmicKrisp in Mesa is the implementation Khronos is pointing at, and MoltenVK is the legacy route.

Source: [Read the full article](https://www.phoronix.com/news/Vulkan-Macs-Go-KosmicKrisp)

---

**Source:** [KosmicKrisp Now The Go-To Solution For Vulkan On Macs In Place Of MoltenVK](https://www.phoronix.com/news/Vulkan-Macs-Go-KosmicKrisp)
