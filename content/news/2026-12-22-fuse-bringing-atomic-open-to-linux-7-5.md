---
title: "FUSE Bringing Atomic Open To Linux 7.5"
date: 2026-12-20T09:00:00+00:00
author: "Punit Naran"
description: "The FUSE changes have been submitted for Linux 7.5 in further improving user-space file-system implementations. The main feature highlight for this next kernel is atomic open suppo"
tags: ["Go", "Community"]
draft: true
---

FUSE has been getting steady attention in the Linux kernel, and the patches submitted for Linux 7.5 aim at one of the long-standing friction points of user-space file systems: too many round trips to serve a single file operation. The headline feature is **atomic open**, exposed as `FUSE_OPEN_ATOMIC`.

## What Happened

FUSE changes have been submitted for Linux 7.5, continuing work on improving how user-space file systems are implemented. The main feature highlight is atomic open support, which combines a FUSE lookup with an open or create into a single call rather than two separate ones.

According to the submission notes, the atomic open work was developed with Claude Code and went through nine rounds of revisions before being deemed ready for introduction in Linux 7.5.

## Why It Matters

FUSE file systems live in user space, so every kernel-level file operation may need to cross into a daemon and back. Splitting what is conceptually one operation — resolve the name, then open it — into two separate requests doubles that overhead for every path lookup followed by an open or create.

Merging the two steps cuts the interaction down, which should help performance for FUSE network file systems, where the cost of each round trip is amplified by the network. That said, no performance numbers were shared as part of the v9 patch series, so the magnitude of the improvement remains unquantified for now.

The nine revision cycles are also worth noting on their own. A FUSE change touching core open semantics has been reviewed and iterated on extensively before landing, which is a reasonable sign of how much scrutiny this path attracts.

## Key Details

- **Feature name:** `FUSE_OPEN_ATOMIC`
- **What it does:** combines a FUSE lookup and an open or create into a single call
- **Target:** Linux 7.5, the first Linux kernel version of 2027
- **Development:** worked on by Claude Code, nine rounds of revisions, now considered ready for Linux 7.5
- **Expected benefit:** improved performance for FUSE network file systems
- **Benchmarks:** none shared with the v9 patch series

Schematically, the change collapses two kernel-to-daemon interactions into one:

```text
Without FUSE_OPEN_ATOMIC:
  kernel -> daemon:  FUSE_LOOKUP            (resolve the name)
  daemon -> kernel:  attributes
  kernel -> daemon:  FUSE_OPEN / FUSE_CREATE (open or create the file)
  daemon -> kernel:  file handle

With FUSE_OPEN_ATOMIC (Linux 7.5):
  kernel -> daemon:  FUSE_OPEN_ATOMIC        (lookup + open/create in one call)
  daemon -> kernel:  attributes + file handle
```

*(Illustrative sequence only — not literal kernel source.)*

## Other FUSE Work in Linux 7.5

Atomic open isn't the only change in the queue. Linux 7.5 also brings an efficiency improvement in which FUSE now caches unsupported `ioctl` requests. Repeated calls for an `ioctl` the file system doesn't support can now be answered without another trip to user space each time.

Rounding out the submission are various bug fixes, as outlined in the FUSE pull request for this kernel cycle.

## What To Watch Next

The main open question is measurable impact. With the patch series described as an improvement for FUSE network file systems but shipping without numbers, the practical gain will likely be visible in real workloads before it's documented — directory-heavy access patterns and anything that opens files by name in tight loops being the most likely beneficiaries.

For anyone maintaining a FUSE-based file system, `FUSE_OPEN_ATOMIC` is the piece to read up on when Linux 7.5 lands: it changes the shape of the request handling in the daemon, since lookups and opens may now arrive merged.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-FUSE)
