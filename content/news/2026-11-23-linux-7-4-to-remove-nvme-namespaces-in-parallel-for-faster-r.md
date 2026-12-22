---
title: "Linux 7.4 To Remove NVMe Namespaces In Parallel For Faster Results"
date: 2026-11-22T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.4 To Remove NVMe Namespaces In Parallel For Faster Results Written by Michael Larabel in Linux Storage on 21 November 2026 at 08:24 PM EST. 7 "
tags: ["Go", "Community"]
draft: true
---

Linux storage administrators who routinely tear down NVMe namespaces are about to get a speed bump in the kernel. A patch merged this week changes how the NVMe subsystem deletes namespaces — from a serial, one-at-a-time walk to a parallel sweep that lets the expensive waits overlap.

## What happened

The change landed in the block subsystem fixes pulled for the Linux 7.4-rc4 release, which was due out Sunday. Alongside the usual bug fixes, the pull request carried an optimization to the NVMe code: `nvme_remove_namespaces()` no longer removes a controller's namespaces sequentially. Instead, removals go through an async domain and the kernel waits for all of them before returning.

The work was done by software engineer Qiliang Yuan, who described the problem in the patch description:

> "nvme_remove_namespaces() removes the namespaces of a controller one after another. Each removal waits for RCU grace periods in del_gendisk() for the namespace and for its multipath head, about 20 ms in all. Deleting a controller, such as disconnecting from a fabrics target, thus takes time proportional to its namespace count, over a second for 64 namespaces."

Yuan also noted that scanning had the same problem until it was fixed by an earlier commit:

```text
4e893ca81170 ("nvme_core: scan namespaces asynchronously")
```

"This patch makes it possible to remove the namespaces through an async domain the same way, and wait for all of them before returning," Yuan wrote. "Each removal still waits about 20 ms, but the waits now overlap: a grace period is system-wide, so removals that wait at the same time are released by the same grace periods instead of each needing its own."

## Why it matters

NVMe namespaces let you split a single physical device into logically isolated storage volumes. That capability is widely used for multi-tenant environments, workload isolation, and security boundaries — which means namespace creation and destruction are not rare operations. They happen during provisioning, teardown, and controller disconnects.

Before this patch, removing a controller meant paying roughly 20 ms per namespace in serial. For 64 namespaces, that pushed disconnect time past a second, and the cost scaled linearly with namespace count. In complex modern server deployments — dense NVMe backplanes, fabrics targets, automation that churns through namespaces — that becomes a measurable bottleneck.

The parallel approach doesn't eliminate the per-namespace cost. Each removal still waits on RCU grace periods in `del_gendisk()` for both the namespace and its multipath head. The win is that grace periods are system-wide: removals that are waiting concurrently are released by the same grace period rather than each requiring its own round trip. Total wall-clock time drops from "proportional to namespace count" to something much closer to the cost of a single removal.

## Key details

- **Merged for:** Linux 7.4, via this week's block pull request.
- **Shipped in:** the Linux 7.4-rc4 kernel release due Sunday.
- **Author:** Qiliang Yuan.
- **Function affected:** `nvme_remove_namespaces()`, with waits occurring in `del_gendisk()` for the namespace and its multipath head.
- **Prior per-namespace cost:** roughly 20 ms each; over a second for 64 namespaces.
- **Precedent:** namespace scanning was already parallelized by commit `4e893ca81170` ("nvme_core: scan namespaces asynchronously"). This change brings removal in line with that behavior.
- **Beneficiaries:** multi-tenant setups, workload isolation, security-isolated volumes, and NVMe-oF fabrics targets where controllers get disconnected frequently.

If your infrastructure creates and destroys NVMe namespaces as part of normal operation, this is the kind of change you'll notice without touching any configuration — it just makes teardown faster.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-NVMe-NS-Parallel)

---

**Source:** [Linux 7.4 To Remove NVMe Namespaces In Parallel For Faster Results](https://www.phoronix.com/news/Linux-7.4-NVMe-NS-Parallel)
