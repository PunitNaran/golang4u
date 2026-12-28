---
title: "Shotcut 27.1 Alpha Introduces New Vulkan GPU Pipeline, New Optional AI Features"
date: 2026-12-27T09:00:00+00:00
author: "Punit Naran"
description: "Following the recent OpenShot 4.3 video editor release with a full Vulkan video pipeline, fellow open-source video editor Shotcut is introducing a new experimental Vulkan video pip"
tags: ["Go", "Community"]
draft: true
---

Shotcut, one of the longest-running open-source video editors, has moved its GPU processing story onto Vulkan. Shotcut 27.1 Alpha landed today with an experimental Vulkan video pipeline, a deprecation notice for its older OpenGL/Movit path, and a new batch of assistant features — some of which are AI-powered and opt-in.

## What happened

The release follows OpenShot 4.3, which shipped a full Vulkan video pipeline. Shotcut's 27.1 Alpha is its own answer: a new Vulkan GPU processing pipeline built on top of **libplacebo**, working across Windows, Linux, and macOS.

Alongside the pipeline, 27.1 Alpha introduces a "Coproducer" feature — a set of assistant utilities covering both AI and non-AI capabilities. The AI parts are explicitly optional. There's also optional AI chat that talks to an OpenAI-compatible API, plus external API support through the Model Context Protocol (MCP). Security fixes and other enhancements round out the release, as detailed in the GitHub release announcement.

## Why it matters

Two things stand out for anyone who maintains video tooling or builds around FFmpeg-style processing stacks.

First, the direction of travel is now clear: libplacebo + Vulkan is becoming the common substrate for open-source editors, and Shotcut has deprecated its OpenGL/Movit mode with likely removal in 2027. If you have scripts, presets, or documentation that assume Movit, that's a sunset clock you can hear ticking.

Second, the Coproducer model — a plugin/assistant layer that can reach an OpenAI-compatible endpoint or an MCP server — is the same architectural shape you see in Go services that front LLM providers. It's a useful signal that desktop creative tools are adopting the vendor-neutral "any OpenAI-compatible API" convention rather than locking into one provider.

## Key details

- **New Vulkan GPU pipeline**, built on libplacebo, running on Windows, Linux, and macOS.
- **Hardware video decoding and hardware encoding** within the new pipeline.
- **16-bit floating point linear GPU filtering** and video preview on the GPU path.
- **GPU proxy generation** for smoother editing of high-resolution sources.
- **HDR tone mapping and SR to HDR** support.
- **OpenGL/Movit mode deprecated**, with removal likely in 2027.
- **Coproducer** assistant utilities, mixing AI and non-AI features.
- **Optional AI chat** against an OpenAI-compatible API; **MCP** support for external APIs.
- **Security fixes** and general enhancements included.

## Trying the Vulkan path

If you want to confirm your driver stack is in decent shape before testing the new pipeline, `vulkaninfo` is the quickest sanity check:

```shell
# Confirm a Vulkan loader and at least one device are visible
vulkaninfo --summary

# List physical devices only (driver + device name + API version)
vulkaninfo --summary | grep -iE 'deviceName|driverName|apiVersion'
```

Note that the pipeline in 27.1 Alpha is **experimental** — treat it as a preview build, keep your project files backed up, and don't point it at irreplaceable media.

## What's next

Shotcut 27.1 stable is expected before the end of January, which gives alpha testers roughly a month to shake out issues on the Vulkan backend before it becomes the default-supported path. Given the deprecation timeline for OpenGL/Movit, the more relevant question isn't whether the Vulkan pipeline will mature — it's how cleanly projects migrate off Movit before that 2027 removal lands.

Source: [Read the full article](https://www.phoronix.com/news/Shotcut-27.1-Alpha)
