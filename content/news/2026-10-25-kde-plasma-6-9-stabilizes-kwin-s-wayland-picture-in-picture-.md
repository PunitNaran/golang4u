---
title: "KDE Plasma 6.9 Stabilizes KWin's Wayland Picture-In-Picture Support"
date: 2026-10-24T09:00:00+00:00
author: "Punit Naran"
description: "KDE Plasma 6.9 Stabilizes KWin&#039;s Wayland Picture-In-Picture Support Written by Michael Larabel in KDE on 23 October 2026 at 08:56 PM EDT. 12 Comm"
tags: ["Go", "Community"]
draft: true
---

Plasma 6.8 landed barely a week ago, and KDE is already moving on to the next batch of features. The headline for this week: KWin's implementation of Wayland's Picture-in-Picture protocol has been declared stable and is enabled by default in Plasma 6.9.

## What happened

Michael Larabel reports on Phoronix that with KDE Plasma 6.8 shipping just more than a week before 23 October 2026, KDE developers have swung straight into feature work for Plasma 6.9. The standout item is compositor-side Picture-in-Picture: KWin's support for the Wayland PIP protocol is no longer treated as a work-in-progress and is on by default for Plasma 6.9 users.

That means web browsers and any other application that implements the Wayland picture-in-picture protocol get a working out-of-the-box experience on Plasma 6.9 — pop a video out of its host window, keep it floating while you work in something else, no opt-in required.

## Why it matters

Picture-in-Picture on Wayland has always been a two-sided story. An application can ask for it, but the behavior ultimately depends on the compositor implementing the protocol correctly and consistently. Stabilizing that support inside KWin — KDE's compositor — settles the piece that most Wayland desktop users actually run into.

A few practical takeaways:

- **It's protocol support, not a KDE extension.** Because this is KWin's side of the Wayland picture-in-picture protocol, anything that speaks the protocol benefits, not just one specific browser.
- **No configuration step.** Stable plus enabled by default is the difference between a feature you have to hunt for and one that just works after an upgrade.
- **Browsers are the first payoff.** Larabel calls out web browsers specifically as the users who can now enjoy the experience out of the box.

## Key details

- **Plasma 6.9:** KWin's Wayland Picture-in-Picture support declared stable and enabled by default.
- **Timing:** Plasma 6.8 shipped "just more than one week ago," which puts the feature work for 6.9 into sharp relief — KDE is already layering new features on top of a freshly released stable branch.
- **Plasma Browser Integration** now supports the Brave web browser, extending the integration beyond its previous set of browsers.
- **Plasma 6.8.2** is in the works as a point release, bringing fixes for issues with multi-monitor setups and a variety of other regressions. If you're running 6.8 and hitting display or regression problems, that's the release to watch.
- **Where the details live:** the ongoing "This Week in Plasma" series is where KDE posts the fuller rundown of these changes.

## What the announcement doesn't cover

The source is a short weekly roundup, so a few things are left open: no specific Plasma 6.9 release date, no details on which protocol features or compositor behaviors changed during stabilization, and no version requirements spelled out for Brave support in Plasma Browser Integration. Nor is a shipping date given for 6.8.2. If you need those specifics, "This Week in Plasma" is the authoritative place to check rather than the summary.

For anyone tracking where Wayland desktop Linux is heading, this is a small but meaningful checkpoint: a protocol that has been in development for a while is now stable and on by default in a mainstream compositor, one week after the previous stable release shipped. That pace — 6.8 out, 6.9 feature work underway immediately — is how KDE has been operating, and it puts the picture-in-picture capability in front of users well before most people would expect it.

Source: [Read the full article](https://www.phoronix.com/news/KDE-Plasma-6.9-Wayland-PiP)

---

**Source:** [KDE Plasma 6.9 Stabilizes KWin's Wayland Picture-In-Picture Support](https://www.phoronix.com/news/KDE-Plasma-6.9-Wayland-PiP)
