---
title: "Distrobox 2.0 Released Following Rewrite In Go"
date: 2026-12-25T09:00:00+00:00
author: "Punit Naran"
description: "It's been a while since having any news to report on Distrobox for this software that makes it easy to 'use any Linux distribution inside your terminal' but in time for Christmas i"
tags: ["Go", "Community"]
draft: true
---

## Distrobox 2.0 Lands With A Full Rewrite In Go

If you've ever wished you could grab a package from a distribution you don't run, without installing that distribution, Distrobox has been the answer for years. The tool that promises to let you "use any Linux distribution inside your terminal" just shipped its biggest change since day one: Distrobox 2.0, announced over the Christmas holiday, is a complete rewrite of the project in Go.

## What Happened

Distrobox 1.x was written in POSIX shell scripts. It was lightweight, portable in the traditional sense, and served as a thin, friendly wrapper around container managers such as Docker and Podman. Version 2.0 throws that away. The entire tool has been rewritten in the Go programming language, and the result ships as a single binary rather than a collection of shell scripts.

According to the release notes, most of the CLI arguments and day-to-day usage stay the same — a deliberate choice, since the existing interface was already doing its job. The rewrite is under the hood: a single compiled binary instead of interpreted scripts, plus the improvements that come with being able to write real software in a real language.

## Why It Matters

A rewrite from shell to a compiled language changes what the project can reasonably do. Shell scripts are easy to ship and easy to read, but they scale poorly once you need proper argument parsing, structured error handling, hardware detection, and a meaningful test suite. Those are exactly the areas the 2.0 release calls out.

Two of them are worth singling out for anyone running GPUs in containers:

- **Better NVIDIA and AMD ROCm integration.** GPU passthrough into containers has historically been the fiddliest part of the container-on-the-desktop experience. Tightening that up matters for machine learning workloads and anything else that expects to see the device.
- **Increased test coverage.** Shell scripts are notoriously hard to test properly. Rewriting in Go makes automated coverage practical, which is a strong signal of long-term maintenance intent.

For users, the practical win is simpler distribution: one binary instead of a script tree. For anyone doing GPU compute in a container — a common Go-adjacent workflow when prototyping with ONNX or interfacing with Python ML toolchains — the ROCm and NVIDIA improvements are the headline.

## Using Distrobox 2.0

Because the CLI was kept deliberately compatible, the workflow you already know should carry over. The general shape of a session looks like this:

```bash
# Create a container from a distribution
distrobox create --name fedora-testing --image fedora:latest

# Drop into the container's shell
distrobox enter fedora-testing

# Inside the container: install and run whatever you need
sudo dnf install golang
go version

# Exit and list your containers
exit
distrobox list
```

Distrobox doesn't replace Docker or Podman — it sits on top of whichever container manager is available on your system, handling the parts that make a container feel like part of your desktop: home directory sharing, integrated applications, and a shell that behaves like the host's. Check the GitHub release page for the exact flags and options in 2.0, since the rewrite is the point at which the CLI surface may have picked up new arguments alongside the preserved ones.

## Getting It

Distrobox 2.0 downloads and full release details are available on the project's GitHub page. If you're maintaining dotfiles or CI images that currently invoke Distrobox 1.x shell scripts, the move to a single binary is worth testing early — the interface is meant to be stable, but packaging assumptions around the old script layout are the most likely place for friction.

Source: [Read the full article](https://www.phoronix.com/news/Distrobox-2.0-Released)
