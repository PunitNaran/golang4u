---
title: "GNU Linux-Libre 7.4 Released, 'Free The Firmware' Call To Reverse Engineer More Firmware"
date: 2026-12-21T09:00:00+00:00
author: "Punit Naran"
description: "GNU Linux-Libre 7.4 Released, &quot;Free The Firmware&quot; Call To Reverse Engineer More Firmware Written by Michael Larabel in Linux Kernel on 20 De"
tags: ["Go", "Community"]
draft: true
---

GNU Linux-libre 7.4-gnu is out, and this release carries two things worth attention: the usual round of blob-stripping for a fresh kernel branch, and an announcement that the project believes cleaning alone is no longer enough. Modern hardware increasingly refuses to function without proprietary firmware, so the project is now calling for community-driven reverse engineering instead.

## What happened

Following the Linux 7.4 stable kernel release, the GNU Linux-libre downstream kernel — version 7.4-gnu — has been published. The Linux-libre variants of the kernel strip out non-free-software microcode and firmware elements, remove blob-like data embedded in the C code, and disable the ability to load non-free kernel modules. The result is a kernel that contains no proprietary code and cannot execute any.

Alongside the release, the project announced a **"Free The Firmware" initiative**: a Wiki hosted at FreeTheFirmware.org to coordinate work on reverse-engineering device firmware and other firmware-freeing community efforts. The project frames it as a response to the reality that "hardware simply refuses to work in freedom" — a growing share of devices, from WiFi chips to GPUs, expect binary blobs at run-time, and there is no free path to making them work unless someone rewrites the firmware.

## Why it matters

The Linux-libre kernels are the reference point for anyone who cares about how much of their system is actually auditable and modifiable. Every upstream release forces new work: drivers appear with embedded blobs, existing drivers get new binary payloads, and the cleaning patches have to keep up. That maintenance burden grows with each kernel cycle.

The Free The Firmware initiative is a notable shift in framing. Rather than continuing to remove firmware-dependent support and leave users without hardware, the project is attempting to organize the reverse-engineering effort that would let that hardware work under free software. It's an acknowledgment that the freedom problem is now mostly a firmware problem, not a kernel problem.

## Key details of the 7.4-gnu release

**Drivers that no longer need cleaning** — these were removed from the upstream Linux 7.4 kernel, so Linux-libre could drop its patches for them:

- Moxa Intellio tty
- VUB300 USB to SDIO/SD/MMC host controller
- Realtek RTL8723BS SDIO WiFi adapter

**New blob handling** — blob names showed up in new Linux drivers, including:

- Realtek RTL8723B
- Qualcomm Bluetooth

The release also called out blobs containing executable code disguised as arrays of numbers in a new driver — a reminder that "blob detection" isn't always a matter of finding an obviously named binary blob.

**Updated cleaning of existing drivers:**

- AMDGPU
- Adreno GPU
- Iris VPU
- Intel iwlwifi
- Realtek RTW89 WiFi
- Intel AVS
- Intel and Mediatek Bluetooth
- Realtek PHYs
- NXP WiFi
- USB Moxa UPORT Serial
- AW88399 HD-audio side codec

The release also ships new artwork for GNU Linux-libre 7.4-gnu.

## Getting it

GNU Linux-libre 7.4 downloads and more details on the Free The Firmware initiative are available in the project's mailing list announcement.

Source: [Read the full article](https://www.phoronix.com/news/GNU-Linux-Libre-7.4-gnu)

---

**Source:** [GNU Linux-Libre 7.4 Released, 'Free The Firmware' Call To Reverse Engineer More Firmware](https://www.phoronix.com/news/GNU-Linux-Libre-7.4-gnu)
