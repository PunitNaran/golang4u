---
title: "KDE Plasma 6.9 Stabilizes KWin's Wayland Picture-In-Picture Support"
date: 2026-10-24T09:00:00+00:00
author: "Punit Naran"
description: "KDE Plasma 6.9 Stabilizes KWin&#039;s Wayland Picture-In-Picture Support Written by Michael Larabel in KDE on 23 October 2026 at 08:56 PM EDT. 12 Comm"
tags: ["Go", "Community"]
draft: true
---

## KDE Plasma 6.9 Stabilizes KWin's Wayland Picture-In-Picture Support

Picture-in-picture on Wayland has been one of those long-standing gaps in the Linux desktop story — a feature users expect from browsers and media players that desktop compositors simply couldn't honor. KDE Plasma 6.9 closes that gap at the compositor level, with KWin's implementation of the Wayland picture-in-picture protocol now declared stable and enabled by default.

### What happened

Plasma 6.8 shipped just over a week ago, and KDE developers have already shifted into feature work for Plasma 6.9. The headline for this week: KWin's support for Wayland's Picture-In-Picture (PIP) protocol has been marked stable and is switched on by default in Plasma 6.9.

That means the compositor support no longer requires anything special to activate. Web browsers and other applications that speak the Wayland picture-in-picture protocol get an out-of-the-box floating-video experience on Plasma 6.9, rather than content being confined to its originating window.

### Why it matters

Picture-in-picture is a compositor job, not just an application job. An app can request that a surface be detached and floated, but it's the compositor that has to actually implement the protocol and keep the floating surface managed correctly alongside the rest of the desktop. With the protocol stabilized in KWin, the work shifts back to client applications: browsers and media players that already expose PiP on Wayland can now rely on a mainstream desktop environment handling it properly.

It's also a meaningful signal about where Wayland desktop work is heading. Plasma 6.8 and 6.9 aren't just bug-fix cycles — the feature list is filling in the pieces of the Wayland experience that had previously been desktop-environment-specific.

### Key details

- **KWin + Wayland PiP protocol:** stable in Plasma 6.9 and enabled by default — no opt-in required.
- **Beneficiaries:** web browsers and any other application using the Wayland picture-in-picture support.
- **Cadence:** Plasma 6.8 landed just over a week before this announcement, with Plasma 6.9 feature work ramping up immediately after.
- **Plasma Browser Integration:** now supports the Brave web browser.
- **Plasma 6.8.2:** the upcoming point release carries fixes for issues with multi-monitor setups plus a variety of other regressions.
- **Where to follow:** the latest KDE Plasma developments are detailed in *This Week in Plasma*, the series by the Plasma team that Michael Larabel covered for this report (published 23 October 2026).

### Checking your session type

Picture-in-picture support here is specifically a Wayland protocol feature, so it's worth confirming which session you're running before you expect floating video to behave:

```shell
# Check whether the current session is Wayland or X11
echo "$XDG_SESSION_TYPE"
```

If that prints `wayland`, you're in the session where KWin's stabilized PiP protocol applies. If it prints `x11`, you're on the X11 session, which is outside the scope of this change.

### What's next

With PiP out of the way as a compositor concern, the near-term Plasma work is split between continuing feature development for 6.9 and cleaning up 6.8. The 6.8.2 point release addresses multi-monitor problems and assorted regressions, which is the usual trade-off: new compositor features land, and the maintenance branch catches the fallout. Users running multi-monitor rigs on 6.8 should keep an eye on 6.8.2 rather than carrying known regressions forward.

Source: [Read the full article](https://www.phoronix.com/news/KDE-Plasma-6.9-Wayland-PiP)

---

**Source:** [KDE Plasma 6.9 Stabilizes KWin's Wayland Picture-In-Picture Support](https://www.phoronix.com/news/KDE-Plasma-6.9-Wayland-PiP)
