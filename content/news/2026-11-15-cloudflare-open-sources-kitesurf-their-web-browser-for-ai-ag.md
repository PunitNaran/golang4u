---
title: "Cloudflare Open Sources Kitesurf: Their Web Browser For AI Agents"
date: 2026-11-13T09:00:00+00:00
author: "Punit Naran"
description: "Cloudflare Open Sources Kitesurf: Their Web Browser For AI Agents Written by Michael Larabel in Free Software on 13 November 2026 at 04:07 PM EST. 9 C"
tags: ["Go", "Community"]
draft: true
---

## Cloudflare Kitesurf Goes Open Source

Browsing the web is still the hardest part of an AI agent's job — not because pages are hard to read, but because reading them the traditional way means running a full browser. Cloudflare has now released **Kitesurf**, the stateless browser it announced earlier this year, as open source under the **Apache 2.0 license**.

## What Happened

Cloudflare announced Kitesurf earlier in 2026 as a web browser designed specifically for AI agents rather than humans. After building out the feature set, the company has followed through on its commitment to release it. The code is now publicly available on GitHub, and the project site at [kitesurf.dev](https://kitesurf.dev) carries the details.

Kitesurf isn't a Chromium fork or a headless wrapper around one. It runs on **Cloudflare Workers** and parses HTML, handles CSS, and executes JavaScript — all without a browser container in the loop.

## Why It Matters

The traditional approach to agent browsing — a real browser engine, often headless Chromium, running in a container — is heavy. Each session consumes meaningful CPU and memory, and scaling that out to thousands of concurrent agents gets costly fast.

Cloudflare's stated goal addresses exactly that:

> "Our main goal is to give AI agents a lightweight, efficient browser — one that can load websites, execute JavaScript, and interact with pages while using less CPU and memory than a full browser like Chromium, and scaling on demand across Cloudflare's global Workers network."

Two things stand out. First, the design is explicitly **stateless**, which fits agents that make short-lived, task-oriented requests rather than maintaining a session. Second, the target runtime is Workers, meaning Kitesurf inherits Cloudflare's global edge network for scaling instead of requiring an orchestration layer of container fleets.

For developers, the Apache 2.0 release also matters independently of Cloudflare's platform. A browser engine written for Workers isn't portable off that platform for free, but the license means the code can be forked, studied, and reused without the restrictions of a source-available or BSL-style arrangement.

## Key Details

- **License:** Apache 2.0 — permissive, with an express patent grant.
- **Runtime:** Built on Cloudflare Workers.
- **Capabilities:** HTML parsing, CSS handling, JavaScript execution.
- **No browser container:** Runs without Chromium or a headless browser process.
- **Stateless:** Designed around short-lived agent requests rather than persistent sessions.
- **Scaling:** Leverages Cloudflare's global Workers network for on-demand scale.
- **Availability:** Source on GitHub, docs and project info at kitesurf.dev.

## Getting The Code

The repository lives on GitHub, linked from the announcement and project site:

```sh
# Project site: https://kitesurf.dev
# Source: Kitesurf on GitHub (Apache 2.0)

# Clone the repo — grab the exact URL from kitesurf.dev or the
# Cloudflare announcement post, then:
git clone <kitesurf-repo-url>
cd kitesurf

# Verify the license before you build on it
head -5 LICENSE
```

If you're already deploying to Workers, Kitesurf slots into the same deployment model you'd use for any other Worker — no container image to build, no browser binary to ship, no per-session process to manage. If you're running agents on your own infrastructure, the Apache 2.0 license at least puts the implementation in reach, though the Workers dependency is the obvious thing to evaluate first.

The announcement drew a modest but real response — Phoronix logged nine comments within hours of publication — which suggests agent-oriented tooling is a space developers are watching closely.

Source: [Read the full article](https://www.phoronix.com/news/Cloudflare-Kitesurf-Open-Source)

---

**Source:** [Cloudflare Open Sources Kitesurf: Their Web Browser For AI Agents](https://www.phoronix.com/news/Cloudflare-Kitesurf-Open-Source)
