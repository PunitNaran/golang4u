---
title: "Linux 7.5 Prepares Attestation Subsystem"
date: 2026-12-22T09:00:00+00:00
author: "Punit Naran"
description: "The Linux Trusted Security Module (TSM) changes merged today for the Linux 7.5 kernel have laid out the initial Attestation Subsystem..."
tags: ["Go", "Community"]
draft: true
---

Linux 7.5 just gained a home for the hardware that proves a machine is trustworthy. Merged alongside today's Trusted Security Module (TSM) changes, a new Attestation Subsystem lands in `drivers/attestation/` — a single kernel home for the Root of Trust (ROT) drivers that have historically been scattered across technology-specific interfaces.

## What happened

The TSM merge for Linux 7.5 established an initial Attestation Subsystem in the kernel tree. Per the accompanying documentation, it is "intended to support drivers for all Roots of Trust (ROTs), both local to the CPU and on-device ROTs accessed through SPDM." The directory `drivers/attestation/` now exists to house those drivers going forward.

The problem this solves was spelled out on the kernel mailing list:

> "Linux has several attestation interfaces, each tied to one technology. Extending a measurement takes device-specific flows for TPM, CCA, TDX and SEV, none of them discoverable, and requesting a signed quote takes another set, SPDM included. A new root of trust has no logical home short of squeezing it into `tsm_report` and `tsm_mr`: `tsm_report` covers reports alone, the MRs went to `tsm_mr`, and SPDM fits neither."

## Why it matters

Attestation is how a machine answers the question "are you running what you claim to be running, and has anything been tampered with?" Today that answer requires different code paths depending on the silicon. TPM2, Intel TDX, AMD SEV-SNP, Arm CCA, FIRME, Caliptra, and SPDM-backed devices each bring their own flow — and none of them were discoverable through a common interface.

The stated goal of the new subsystem is to "support platform, TEE and device roots of trust through one model... so that a program extends a register or asks for evidence without knowing the hardware behind it." That is the same kind of abstraction Go developers live with daily: one interface, many implementations, no type switch on the underlying hardware.

ROT technology has become significant in the server space. As the documentation puts it, ROTs "are used to ensure the supply chain has not been tampered with and confirm directly that devices are running expected untampered firmware and software."

## Key details

- **What a ROT is:** "In general a ROT is a HW device that securely holds a private key, can generate a signed evidence reflecting its current state and often includes a measurement register system to create a tamper proof log signed by its private key." A Trusted Platform Module is the well-known example, though "many different specifications for much simpler ROTs exist now."
- **Extra capabilities:** "Sophisticated ROTs may also provide functions like sealing."
- **Coverage:** TPM2, TDX, SEV-SNP, Arm CCA, FIRME, Caliptra, and PCI/TSM-backed devices — spanning CPU-local roots of trust and on-device roots reached over SPDM.
- **Why `tsm_report` / `tsm_mr` weren't enough:** the former covers reports alone, measurement registers were moved to `tsm_mr`, and SPDM fits neither. A new ROT previously had no logical home.
- **Where it lives:** `drivers/attestation/`, merged with the TSM changes in Linux 7.5.

## Tracking it in a tree

If you're following along in a Linux 7.5 checkout, the new subsystem is easy to trace:

```shell
# Follow the history of the new attestation directory
git log --oneline -- drivers/attestation

# See what the subsystem documentation says
ls Documentation/*attestation* 2>/dev/null
```

For anyone writing Go services that talk to platform attestation, the practical takeaway is the direction of travel rather than any API available today: kernel-side work is moving toward a single discoverable model for extending registers and requesting signed evidence. The illustrative shape of that goal, expressed in terms a Go programmer would recognize:

```go
// Illustrative only — reflects the stated goal, not a real kernel API.
// "extends a register or asks for evidence without knowing the hardware behind it."
type RootOfTrust interface {
    ExtendRegister(measurement []byte) error
    Evidence() (signedQuote []byte, err error)
}
```

One interface, implemented by TPM2, TDX, SEV-SNP, Arm CCA, FIRME, Caliptra, and SPDM-backed devices alike. That's the point of the subsystem: reduce fragmentation, and give new roots of trust somewhere to live.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-Attestation-Subsystem)
