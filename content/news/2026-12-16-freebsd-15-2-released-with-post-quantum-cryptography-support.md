---
title: "FreeBSD 15.2 Released With Post-Quantum Cryptography Support, Driver Improvements"
date: 2026-12-15T09:00:00+00:00
author: "Punit Naran"
description: "FreeBSD 15.2 Released With Post-Quantum Cryptography Support, Driver Improvements Written by Michael Larabel in BSD on 14 December 2026 at 08:12 PM ES"
tags: ["Go", "Community"]
draft: true
---

FreeBSD's stable channel just picked up a release that reaches well beyond the usual bug-fix fare. FreeBSD 15.2 landed on 14 December 2026 as the latest stable point release, and it ships post-quantum cryptography support, a switch to the LLVM linker by default, and a broad sweep of hardware driver improvements — all while the next major version, FreeBSD 16.0, sits a full year out.

## What Happened

FreeBSD 15.2 is now available for download from FreeBSD.org. The release focuses on the stable channel: driver enhancements, laptop hardware support, package updates, and a set of security fixes. It's explicitly a point release, not a stepping stone toward 16.0, which won't debut until next December. That gives anyone who standardizes on the 15.x line another twelve months of stable-track updates before facing a major upgrade.

The headline items:

- **Post-quantum cryptography via OpenSSH.** With OpenSSH updated to 10.6p2, FreeBSD now automatically creates hybrid ML-DSA-44 / Ed25519 host keys as part of rolling out its PQC support. That means new FreeBSD hosts generate host keys that combine a post-quantum signature algorithm with classical Ed25519, rather than forcing administrators to opt in manually.
- **LLVM linker by default.** Clang now defaults to `ld.lld` unless explicitly overridden. LLVM 21.1.8 is included with this release.
- **Cross-building the base system.** FreeBSD 15.2 ships experimental support for cross-building base system packages on Linux and macOS hosts — useful for CI pipelines and maintainers who don't want a native FreeBSD build box.
- **Laptop support.** A new `backlight_enable` rc.conf option lets you save and restore the backlight level across reboots, alongside other hardware-side laptop improvements.
- **Networking and NIC drivers.** Improved support for a range of 2.5G–10G NIC drivers, SR-IOV support on Intel and Broadcom hardware, 800 Gb/s Ethernet and ConnectX-9 support in the Mellanox MLX5 driver, plus WiFi fixes.
- **Cloud images.** FreeBSD EC2 desktop AMIs on Amazon AWS now boot to a KDE desktop with XRDP enabled.
- **Package updates.** Beyond OpenSSH, the release pulls in OpenZFS 2.4.4, XZ 5.8.4, and other updates.
- **Security fixes.** A variety of security fixes are included, including several recovered recently as a result of AI/LLM-assisted analysis.

## Why It Matters

For anyone running FreeBSD on servers or laptops, the driver work is the practical draw. 2.5G networking has become the default on a lot of consumer and small-business hardware, and adding 800 Gb/s Ethernet plus ConnectX-9 support in MLX5 keeps the driver current with datacenter-grade NICs. SR-IOV on both Intel and Broadcom hardware matters for virtualization and container hosts that need to hand network interfaces directly to guests.

The post-quantum key generation is the more forward-looking change. Rather than leaving PQC as a configuration choice for whoever reads the release notes, FreeBSD wires hybrid ML-DSA-44 / Ed25519 host keys into the default OpenSSH setup. The hybrid mode is the conservative approach: the connection still works with clients that only understand Ed25519, while gaining a post-quantum signature on top.

The linker switch is the change most likely to surprise people. Building with `ld.lld` as the default rather than the traditional BSD linker changes link behavior for anything that depends on linker-specific flags or output details. Ports and build scripts that assumed the old default may need adjusting, so this is worth testing before rolling out broadly.

The `backlight_enable` rc.conf option is small but addresses a long-standing annoyance on laptops, where backlight level resets on every boot.

```sh
# /etc/rc.conf — persist backlight level across reboots
backlight_enable="YES"
```

FreeBSD 15.2 also lands at a moment when security tooling is changing. The release notes call out that many of the included security fixes were recovered recently through AI/LLM-driven work, which is a notable data point about how vulnerability discovery is scaling.

Downloads and full release information are available on FreeBSD.org.

Source: [Read the full article](https://www.phoronix.com/news/FreeBSD-15.2-RELEASE)

---

**Source:** [FreeBSD 15.2 Released With Post-Quantum Cryptography Support, Driver Improvements](https://www.phoronix.com/news/FreeBSD-15.2-RELEASE)
