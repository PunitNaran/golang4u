---
title: "KosmicKrisp Now The Go-To Solution For Vulkan On Macs In Place Of MoltenVK"
date: 2026-11-26T09:00:00+00:00
author: "Punit Naran"
description: "KosmicKrisp Now The Go-To Solution For Vulkan On Macs In Place Of MoltenVK Written by Michael Larabel in Mesa on 25 November 2026 at 08:39 PM EST. 10 "
tags: ["Go", "Community"]
draft: true
---

Vulkan on Apple hardware has quietly gone through a handover. MoltenVK, the project that first made the API viable on macOS and iOS, has been formally retired by the Khronos Group — and the successor is KosmicKrisp, LunarG's fully conformant Vulkan implementation built into Mesa.

## What happened

The Khronos Group announced that the Vulkan Portability Initiative, and by extension MoltenVK, has "done its job" of bringing Vulkan to Apple platforms. With KosmicKrisp now achieving Vulkan 1.4 conformance on Apple Silicon, the portability initiative is being deprecated along with it.

MoltenVK started as a way to layer the Vulkan API on top of Apple's Metal for macOS and iOS. KosmicKrisp, spearheaded by LunarG, now serves as the go-to solution for Vulkan support on modern Apple devices. The two are not parallel options in the long term: MoltenVK is considered deprecated, though shipped applications using it will continue to work.

A detail worth noting is that MoltenVK was the *only* layered Vulkan implementation that used the portability extensions. With KosmicKrisp's more robust implementation inside Mesa, those provisional extensions to the Vulkan specification are no longer needed either.

## Why it matters

- **Conformance, not approximation.** MoltenVK pioneered Vulkan on Apple systems; KosmicKrisp delivers a fully conformant Vulkan 1.4 implementation layered atop Metal.
- **The spec stops carrying Apple-specific baggage.** The provisional portability extensions existed to make Vulkan viable on Apple hardware. With a conformant implementation in place, they can go away.
- **One implementation, upstream.** KosmicKrisp lives in Mesa rather than as a separate compatibility layer, which consolidates the maintenance story for Vulkan on modern Macs.
- **Clear endorsement.** The deprecation is a formal sign-off of Mesa's KosmicKrisp code by LunarG, not a community fork or an unofficial driver.

## Where the boundaries are

KosmicKrisp is not a drop-in replacement for every Mac out there:

- **Apple Silicon only in practice.** MoltenVK will keep working on older Intel-based Macs; KosmicKrisp has no support intentions for that hardware.
- **macOS only.** iOS is not supported by KosmicKrisp at this point, so iOS work still depends on the older stack.
- **Older macOS versions.** MoltenVK continues to cover systems where KosmicKrisp does not target support.
- **No breakage for shipped apps.** Deprecation is not removal — existing applications built against MoltenVK keep functioning.

The current picture in short:

```shell
# Vulkan on Apple platforms — state of play
#
# Apple Silicon + current macOS
#   -> KosmicKrisp (LunarG, in Mesa)   Vulkan 1.4 conformant
#
# Intel Macs / older macOS / iOS
#   -> MoltenVK   deprecated, still functional
#
# Vulkan spec portability extensions
#   -> only MoltenVK used them; no longer needed
```

## What to do with this

If you're targeting modern Apple Silicon Macs, KosmicKrisp is the implementation to plan around — it's what LunarG and Khronos are now pointing to, and it's where conformance work is happening. If you ship software that still touches Intel Macs, older macOS releases, or iOS, keep MoltenVK in your compatibility matrix, but treat it as legacy: it works, it just isn't going anywhere new.

The formal details of the endorsement and the MoltenVK sunset are laid out on the Khronos blog, which is the authoritative source for the deprecation timeline. For a wider technical read on the Mesa side of the transition, the original report by Michael Larabel covers the announcement.

The takeaway for anyone reasoning about graphics on macOS: the era of bending Vulkan to fit Apple's Metal through a bespoke extension set is over, and the era of a standard-conformant implementation in Mesa has started.

Source: [Read the full article](https://www.phoronix.com/news/Vulkan-Macs-Go-KosmicKrisp)

---

**Source:** [KosmicKrisp Now The Go-To Solution For Vulkan On Macs In Place Of MoltenVK](https://www.phoronix.com/news/Vulkan-Macs-Go-KosmicKrisp)
