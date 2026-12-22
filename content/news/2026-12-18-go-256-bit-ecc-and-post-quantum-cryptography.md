---
title: "Go, 256-bit ECC, and Post-Quantum Cryptography"
date: 2026-12-17T09:00:00+00:00
author: "Punit Naran"
description: "Go, 256-bit ECC, and Post-Quantum Cryptography - The Go Programming Language Skip to Main Content Why Go arrow_drop_down Press Enter to activate/deact"
tags: ["Go", "Community"]
draft: true
---

## A post-quantum transition, shipped as a patch release

On December 2, 2026, the U.S. National Security Agency issued an advisory urging an immediate transition to post-quantum cryptography, following cryptographic discoveries disclosed by frontier AI companies. Six days later, the Go project shipped its response: Go 1.27.5 and Go 1.26.12, released December 8, 2026, in a post by Filippo Valsorda (Geomys) and Neal Patel (Google).

The Go project has been working on enabling the transition for years, and the maintainers say the language is "in a good position to protect Go users." The recommendation is straightforward: update to Go 1.27.5 or Go 1.26.12 now, and stay ready to pick up further toolchain releases over the coming months.

## Why it matters

Two distinct threats drive this. First, harvest-now-decrypt-later (HNDL): an attacker records encrypted traffic today and decrypts it once quantum-capable machines arrive. TLS connections to modern peers have already been safe against passive attackers since Go 1.24, when `crypto/tls` began supporting and preferring the post-quantum hybrid `X25519MLKEM768`. Second, legacy peers: connections to servers that don't speak post-quantum key exchange still fell back to 256-bit ECC, which is where the new changes bite.

The supply chain is covered too. The Go Checksum Database transparency log now carries both a legacy Ed25519 signature and a new ML-DSA-44 signature. From Go 1.26.12, Go 1.27.5, and Go 1.28 onwards, `cmd/go` verifies both signatures on the transparency log when downloading Go modules. Older toolchains keep working, but they should not be considered secure indefinitely or against every attacker. That makes local toolchains and CI systems — anything that fetches `go.sum` lines for new or updated dependencies, or toolchain updates — the priority upgrade target.

## Key details

- **TLS 1.3 clients change what they send.** From Go 1.26.12, Go 1.27.5, and Go 1.28, clients negotiating TLS 1.3 send only `X25519MLKEM768` and P-384 key shares. This avoids negotiating X25519 or P-256 with some legacy servers, at the cost of increased latency to servers that support neither.
- **Stronger curves preferred by default.** All clients and TLS 1.3 servers now prefer P-384 and P-521 over X25519/P-256. Restore the previous behavior with the `tlsdemote256ecc=0` GODEBUG setting.
- **Servers lag clients.** TLS 1.3 servers don't currently force an extra round-trip to upgrade X25519/P-256 key shares to P-384 or P-521, and TLS 1.2 servers still respect the client's preference order. Both may change in the future.
- **The CPU cost is real.** In the Go team's testing, client CPU usage per handshake rose 26%-33% when connecting to a PQ-capable server, 110%-147% to other TLS 1.3 servers, and 129%-175% to TLS 1.2 servers. Work is underway to improve this.
- **Authentication is the gap.** Post-quantum TLS authentication is far less available than post-quantum confidentiality. If you rely on publicly trusted certificates — the ones that work in browsers — there is no action available at this time. Chrome, Apple, Mozilla, and Microsoft have announced plans to stop trusting P-256 CAs by March 15, 2027.

## Configuring the new policies

Two opt-in GODEBUG settings let you enforce stricter policies before the defaults change:

```bash
# Require post-quantum key exchange (and TLS 1.3) for every connection
GODEBUG=tlskex=pq go run .

# Practical middle ground: disable standalone X25519/P-256 key exchanges only
GODEBUG=tlskex=no256ecc go run .

# Same, without the proactive key-share cost, allowing an extra round-trip
# to non-PQ TLS 1.3 servers that support P-384 or P-521
GODEBUG=tlskex=no256ecc,tlsdemote256ecc=0 go run .
```

Defaults stay unchanged if these GODEBUGs aren't set. The Go team expects `tlskex=no256ecc` to be practical in many settings and recommends rolling it out now if possible.

Two footguns can silently undo post-quantum protection: setting `tls.Config.CurvePreferences`, and declaring a `go.mod` version older than `go 1.24`. Check both — the second one in particular may unintentionally disable post-quantum

---

**Source:** [Go, 256-bit ECC, and Post-Quantum Cryptography](https://go.dev/blog/go-256ecc-pqc)
