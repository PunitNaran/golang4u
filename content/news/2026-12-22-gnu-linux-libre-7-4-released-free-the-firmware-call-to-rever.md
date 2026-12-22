---
title: "GNU Linux-Libre 7.4 Released, 'Free The Firmware' Call To Reverse Engineer More Firmware"
date: 2026-12-21T09:00:00+00:00
author: "Punit Naran"
description: "GNU Linux-Libre 7.4 Released, &quot;Free The Firmware&quot; Call To Reverse Engineer More Firmware Written by Michael Larabel in Linux Kernel on 20 De"
tags: ["Go", "Community"]
draft: true
---

## A kernel that refuses to ship binary blobs — and a new plan to free the firmware it can't live without

Every upstream Linux release spawns a parallel effort by people who won't accept binary blobs in their kernel. That downstream effort just produced GNU Linux-libre 7.4-gnu, and this time the maintainers paired the release with a call for more firmware reverse-engineering.

## What happened

GNU Linux-libre 7.4-gnu landed shortly after the Linux 7.4 stable kernel release. The `-gnu` flavor is a re-packaged kernel tree whose job is to strip out non-free-software microcode and firmware elements, other blob-like data embedded in C code, and the ability to load non-free kernel modules. It tracks upstream kernel versions, but with that defreezing work applied on top.

Alongside the release, the project acknowledged that most modern hardware depends on firmware loaded at run-time, and announced a **"Free The Firmware" initiative** — a wiki for coordinating work on reverse-engineering device firmware and related firmware-freeing efforts. It's hosted at FreeTheFirmware.org.

Check what kernel your machine is actually running before assuming you're on a libre build:

```shell
# Show the running kernel and its version string
uname -r

# Compare against a distro package view (names vary by distro)
# Upstream:  linux-image-7.4
# Libre:     linux-libre-7.4-gnu
```

## Why it matters

The stated motivation for the initiative is blunt: "hardware simply refuses to work in freedom." Stripping blobs from a kernel is straightforward for drivers that embed firmware as byte arrays in C source. It is much harder when a device's operation genuinely requires proprietary firmware that the vendor will not publish, and no one has documented its format.

That's the gap Free The Firmware is aimed at. Instead of leaving reverse-engineering as scattered, informal effort, the wiki becomes a coordination point — a place where people working on a given device's firmware can find each other and track progress.

## Key details from the 7.4-gnu release

**Cleaning work that could be dropped** — because the drivers themselves were removed in the upstream Linux 7.4 kernel:

- Moxa Intellio tty
- VUB300 USB to SDIO/SD/MMC host controller
- Realtek RTL8723BS SDIO WiFi adapter

**New blob names in new upstream drivers** that had to be handled:

- Realtek RTL8723B
- Qualcomm Bluetooth
- Plus blobs with executable code disguised as arrays of numbers in a new driver

**Updated cleaning for existing drivers:**

AMDGPU, Adreno GPU, Iris VPU, Intel Iwlwifi, Realtek RTW89 WiFi, Intel AVS, Intel and Mediatek Bluetooth, Realtek PHYs, NXP WiFi, USB Moxa UPORT Serial, and AW88399 HD-audio side codec.

The release also brings new artwork for GNU Linux-libre 7.4-gnu.

The scope is easier to grasp as data than as prose:

```go
// Drivers whose GNU Linux-libre 7.4-gnu cleaning could be
// dropped because they were removed upstream in Linux 7.4.
var droppedCleaning = []string{
	"moxa: Intellio tty",
	"vub300: USB to SDIO/SD/MMC host controller",
	"rtl8723bs: SDIO WiFi adapter",
}

// New upstream drivers that introduced blob-like data
// the libre tree had to neutralize.
var newBlobDrivers = []string{
	"Realtek RTL8723B",
	"Qualcomm Bluetooth",
	"unnamed new driver: executable code disguised as number arrays",
}

// Existing drivers with updated cleaning for 7.4-gnu.
var updatedCleaning = []string{
	"AMDGPU", "Adreno GPU", "Iris VPU", "Intel Iwlwifi",
	"Realtek RTW89 WiFi", "Intel AVS", "Intel Bluetooth",
	"Mediatek Bluetooth", "Realtek PHYs", "NXP WiFi",
	"USB Moxa UPORT Serial", "AW88399 HD-audio side codec",
}
```

Downloads for GNU Linux-libre 7.4 and further details on the Free The Firmware initiative were published in the project's mailing list announcement.

Source: [Read the full article](https://www.phoronix.com/news/GNU-Linux-Libre-7.4-gnu)

---

**Source:** [GNU Linux-Libre 7.4 Released, 'Free The Firmware' Call To Reverse Engineer More Firmware](https://www.phoronix.com/news/GNU-Linux-Libre-7.4-gnu)
