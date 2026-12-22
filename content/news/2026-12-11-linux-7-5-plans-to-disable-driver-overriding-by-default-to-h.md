---
title: "Linux 7.5 Plans To Disable Driver Overriding By Default To Help Reduce Bug Report Noise"
date: 2026-12-10T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.5 Plans To Disable Driver Overriding By Default To Help Reduce Bug Report Noise Written by Michael Larabel in Hardware on 9 December 2026 at 0"
tags: ["Go", "Community"]
draft: true
---

Linux has spent years trying to shut down one of the noisiest sources of bogus bug reports: users forcing a device onto a driver it was never meant to bind to. For Linux 7.5, that fight gets a structural fix — `driver_override` is set to be off by default.

## What happened

The `driver_override` sysfs interface lets user-space force a device to match a specific driver, bypassing the normal PCI / device-tree / device ID matching the kernel normally performs. It's an extremely niche knob, but it's also easy to stumble into, and binding a driver to hardware it doesn't match has been known to produce root-triggered kernel oopses across many driver subsystems.

Michael Larabel reports that patches slated for Linux 7.5 flip the default: driver overriding will be disabled unless it's explicitly permitted. A kernel parameter exists to restore the current behavior for anyone who still needs it. The work is already merged to `driver-core.git`'s `driver-core-next` branch ahead of the Linux 7.5 merge window, and barring last-minute objections it should be cleared for 7.5 at month's end.

## Why it matters

Every one of those oopses that doesn't reproduce on supported hardware still lands in a maintainer's inbox. They consume triage time, and they crowd out real regressions. The stated motivation here is broader than the usual "clean up the tracker," though: the report is framed as another attempt at reducing AI- and fuzzing-bot-driven bug reports, where automated tooling goes off the rails and starts probing unsupported driver/device combinations at scale.

The change takes a two-pronged approach rather than just turning the feature off:

- **Disable by default** — override is off unless explicitly allowed.
- **Allow a small allowlist** — subsystems that genuinely depend on the behavior keep working without a taint.
- **New kernel taint** — when override *is* used, the taint lets kernel developers spot early in a bug report that driver overriding was in play, instead of digging through it during triage.

That taint is the pragmatic part. Rather than pretending the feature has no legitimate use, the kernel gets a cheap signal that reframes a bug report the moment it arrives.

## Who keeps the override

The current patches preserve untainted use of `driver_override` for a short list of subsystems:

- VFIO
- PCI stub drivers
- s390 CIO
- SPI
- remoteproc
- UIO
- i.MX SCU
- Slimbus
- Samsung I2S driver code

Everything outside that list loses the behavior unless the relevant parameter is set at boot. The patches name the parameter `allow_driver_override`; a separate parameter restores the existing behavior for users who depend on the current default.

```text
# Kernel command line option introduced with the Linux 7.5 patches
allow_driver_override
```

For anyone maintaining tooling that binds arbitrary devices to arbitrary drivers — device-model experimentation, unusual passthrough setups, hardware bring-up scripts — this is worth checking against your stack before upgrading. If your workflow relied on `driver_override` and isn't on the allowlist above, it needs an explicit opt-in at boot rather than a sysfs write.

The broader takeaway is that the kernel is treating "user forced this binding" as a first-class fact worth recording, not just a rare edge case to tolerate. Whether that meaningfully reduces report volume remains to be seen, but the direction is clear: niche power features should require intent, and intent should be visible in the bug tracker.

Source: [Read the full article](https://www.phoronix.com/news/Linux-Disable-Driver-Override)

---

**Source:** [Linux 7.5 Plans To Disable Driver Overriding By Default To Help Reduce Bug Report Noise](https://www.phoronix.com/news/Linux-Disable-Driver-Override)
