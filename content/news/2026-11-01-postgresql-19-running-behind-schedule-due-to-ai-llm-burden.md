---
title: "PostgreSQL 19 Running Behind Schedule Due To AI/LLM Burden"
date: 2026-10-30T09:00:00+00:00
author: "Punit Naran"
description: "PostgreSQL 19 Running Behind Schedule Due To AI/LLM Burden Written by Michael Larabel in AI on 30 October 2026 at 02:06 PM EDT. 20 Comments The Postgr"
tags: ["Go", "Community"]
draft: true
---

PostgreSQL has shipped a feature release every September or October for years. That rhythm is slipping in 2026, and the culprit is not a missing feature or a stalled commit fest — it's the volume of AI-generated bug reports and patches landing in the project's lap.

## What happened

PostgreSQL 19 is running behind schedule and won't land until at least November, possibly later, according to a blog post from PostgreSQL developer Robert Haas published 30 October 2026. The reason is straightforward: maintainers have been swamped.

Two things are consuming their time. First, a surge of bug reports arriving from AI/LLM agents. Second, the security and bug back-ports those same issues demanded in the older, still-supported branches. Between the two, the review capacity that was supposed to go into validating the v19 release got eaten from both sides.

Haas was blunt about the mechanism:

> "And I think that's also why we had so many late reverts, and why the release itself is delayed. Two factors are at play here. First, because so many more bugs are being found now, it takes more time to fix them. LLMs can draft fixes, but those fixes aren't always correct or compliant with PostgreSQL standards. So, they still need to be reviewed and committed by humans, and those humans have not gotten any smarter between 2025 and 2026."
>
> "Second, time that would have been spent reviewing what went into the release got diverted into addressing security issues and other bugs in the back-branches, and so it took longer to figure out what needed to be reverted before shipping v19."

## Why it matters

The AI-assisted development wave is producing a lot of code — including proposed fixes — but the bottleneck was never authoring. It's review. A patch drafted by an LLM still has to be read, understood, checked against project conventions, and committed by a human maintainer. When the inflow of candidate patches multiplies, the constraint becomes reviewer hours, and those hours don't scale with model throughput.

That has a second-order effect on release quality. "Late reverts" is a strong signal: changes shipped into a release candidate had to be pulled out close to the finish line because problems surfaced after the fact. A delayed release is annoying; a release with reverts is a sign that review capacity fell behind what was merged.

For anyone running PostgreSQL in production, the practical implication is that the annual upgrade target is now a moving number. Plan for the release when it ships, not when the calendar says it historically has.

## Key details

- PostgreSQL's feature releases have historically landed in September–October.
- PostgreSQL 19 is now expected in November at the earliest, and potentially later.
- Robert Haas identified the cause in a blog post on 30 October 2026.
- Bug reports from AI/LLM agents have surged, and the fixes they draft still require human review and commit.
- LLM-drafted fixes are "not always correct or compliant with PostgreSQL standards."
- Maintainer time diverted to security and bug back-ports on older branches.
- That diversion delayed determining which commits needed to be reverted before shipping v19.

## Checking what you're running

If you're tracking the release, the fastest way to confirm what's on a given host is to ask the server directly:

```bash
psql --version
psql -c "SHOW server_version;"
```

`server_version` reports the running instance's version string, which is what you actually want when verifying whether a machine picked up a new major release — the `psql` client binary and the server do not always move together.

The broader story here is one that will keep recurring across open-source projects through 2026 and beyond: AI tooling has made it dramatically easier to *find* and *report* problems, while the human review pipeline that decides what actually gets fixed has not scaled to match. PostgreSQL 19 is just the most visible symptom so far.

Source: [Read the full article](https://www.phoronix.com/news/PostgreSQL-19-Late)

---

**Source:** [PostgreSQL 19 Running Behind Schedule Due To AI/LLM Burden](https://www.phoronix.com/news/PostgreSQL-19-Late)
