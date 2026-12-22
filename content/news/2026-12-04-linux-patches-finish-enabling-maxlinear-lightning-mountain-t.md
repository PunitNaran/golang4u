---
title: "Linux Patches Finish Enabling MaxLinear Lightning Mountain - The Former Intel SoCs"
date: 2026-12-02T09:00:00+00:00
author: "Punit Naran"
description: "Linux Patches Finish Enabling MaxLinear Lightning Mountain - The Former Intel SoCs Written by Michael Larabel in Hardware on 2 December 2026 at 04:31 "
tags: ["Go", "Community"]
draft: true
---

## Five Years Later, Intel's Forgotten Network SoCs Finally Boot Mainline Linux

For years, the MaxLinear "Lightning Mountain" processor existed in the Linux kernel as a pile of orphaned drivers with no board to attach them to. Patches posted to the kernel mailing list today finish that story, adding the missing pieces to bring up a real Lightning Mountain board to a serial console in the mainline kernel.

## What Happened

Phoronix first reported on Lightning Mountain back in 2019, when the SoC appeared in Linux patches before Intel had publicly announced it. That work confirmed the chip was derived from Intel's Atom Airmont cores and aimed at network CPU duties. MaxLinear then acquired Intel's Home Gateway Platform Division in 2021, and upstream enablement stalled — with little reported about the company's mainline kernel contributions afterward, as work appears to have concentrated in a downstream tree instead.

Today's patches, posted to the Linux kernel mailing list, finish the bring-up. From the cover letter:

> "The MaxLinear (formerly Intel) Lightning Mountain SoCs, such as the URX641, are network processors built around Atom Airmont cores. They have no ACPI and no BIOS or UEFI: a U-Boot based boot loader passes a device tree to the kernel. Drivers for several of their peripherals have been in the tree for years (clk-lgm, reset-intel-gw, the Lantiq ASC UART, pinctrl-equilibrium, ...), while the tree has no device tree for any board using them. This series adds what is needed to boot the MxL25641-HDK-6 reference board (URX641, two cores) into a shell on the serial console."

The boot path is unusual for anything shipping in volume:

```
U-Boot (boot loader)
   └─> passes Device Tree to the Linux kernel
         └─> shell on the serial console
```

No ACPI, no BIOS, no UEFI — a U-Boot loader hands a device tree to the kernel, and that is the whole firmware story.

## Why It Matters

The awkward part of Lightning Mountain's upstream history is that the kernel already knew how to talk to the silicon. Drivers for the clock controller (`clk-lgm`), reset controller (`reset-intel-gw`), Lantiq ASC UART, and the `pinctrl-equilibrium` pinctrl driver had been sitting in the tree for years. What was missing was a device tree describing an actual board, so none of it could be exercised on hardware. On a platform without ACPI, the device tree *is* the hardware description — without one, there is no path from driver to running system.

That gap is now closed for the MxL25641-HDK-6 reference board, an URX641 part with two Airmont cores, and it reaches a usable serial console. For anyone working on home gateway, router, or other network-processor hardware, this is the difference between upstream support existing on paper and existing in practice.

## Key Details

- **Silicon:** MaxLinear (formerly Intel) Lightning Mountain SoCs, including the URX641, built on Atom Airmont cores and targeted at network processing.
- **History:** spotted in Linux patches in 2019; MaxLinear acquired Intel's Home Gateway Platform Division in 2021; upstream work then went quiet.
- **Firmware model:** no ACPI, no BIOS, no UEFI. U-Boot boots and passes a device tree to the kernel.
- **Already upstream:** `clk-lgm`, `reset-intel-gw`, the Lantiq ASC UART driver, and `pinctrl-equilibrium`.
- **New in this series:** the device tree and remaining pieces needed to boot the MxL25641-HDK-6 reference board (URX641, two cores) to a serial console shell.

## An AI-Assisted Port

One detail in the cover letter stands out: Claude Code was tasked with figuring out which of MaxLinear's downstream kernel changes still needed to be carried upstream to get a console boot and to get everything working. The resulting patches were then tested on real Lightning Mountain hardware after that process.

It is a concrete, small-scale example of using an AI coding assistant as a diff archaeology tool — mining a vendor's private tree to reconstruct what mainline still lacks. The patches landed as ordinary kernel patches, and the hardware validation still happened the ordinary way, on real boards.

More details are available on the kernel mailing list.

Source: [Read the full article](https://www.phoronix.com/news/Lightning-Mountain-Linux-Finish)

---

**Source:** [Linux Patches Finish Enabling MaxLinear Lightning Mountain - The Former Intel SoCs](https://www.phoronix.com/news/Lightning-Mountain-Linux-Finish)
