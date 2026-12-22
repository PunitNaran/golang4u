---
title: "Linux 7.4 Workqueue Changes Bring A '10 To 100 Times Faster' Optimization"
date: 2026-10-23T09:00:00+00:00
author: "Punit Naran"
description: "Linux 7.4 Workqueue Changes Bring A &quot;10 To 100 Times Faster&quot; Optimization Written by Michael Larabel in Linux Kernel on 22 October 2026 at 0"
tags: ["Go", "Community"]
draft: true
---

Linux workqueues are one of those kernel subsystems that almost nobody thinks about until they're the reason your filesystem feels sluggish. That's about to change: a workqueue optimization merged into Linux 7.4 delivers what Phoronix describes as a 10 to 100 times improvement for idle flushes on large machines — and XFS hits that path on every single log force.

## What Happened

Workqueues in Linux are used for deferring work asynchronously inside the kernel. Previously, flushing a workqueue meant walking one queue per *possible* CPU, whether or not any of them had anything queued. In Linux 7.4, that changed: flushing now visits only the queues that have actually been used since the last prior flush.

The change was authored by longtime Linux developer Tejun Heo and merged today into Linux Git as part of the workqueue pull request. It originated from a report submitted in early September by Huawei engineer Yao Kai, who flagged the overhead in unbounded workqueues.

## Why It Matters

The cost of that per-CPU walk scales with core count, which makes it disproportionately painful on modern high-core-count hardware. On a 128-CPU machine, Yao Kai reported the XFS CIL workqueue — flushed on every log force — spending up to 64 microseconds per flush just in the walk. Multiply that across a busy filesystem and it stops being noise.

If you run on a large Intel Xeon or AMD EPYC server, or anything else with dense core counts, this is exactly the class of machine where the win is biggest. Check your scale with:

```bash
nproc          # logical CPUs the kernel sees
lscpu | grep -E 'Socket|NUMA node'   # sockets and NUMA topology
uname -r       # kernel version you're currently on
```

The more CPUs, the more per-CPU workqueues the old code had to visit on every flush.

## Key Details

From Tejun Heo's commit message, the measured impact includes:

- **XFS CIL workqueue:** up to 64us per flush spent in the walk on a 128-CPU machine.
- **Idle per-CPU workqueue flushes (192-CPU, 2-node machine):** 40k → 4.2M flushes per second.
- **Idle unbound workqueue flushes (same machine):** 450k → 4.3M per second.
- **16 threads each queueing a work item and flushing:** 30k → 110k flushes per second on a per-CPU workqueue, and 60k → 180k on an unbound one.
- **Dense flushes with every per-CPU workqueue active:** unchanged on per-CPU workqueues.
- **Dense flushes, unbound workqueues:** 15–20% slower.
- **The queue path itself is unchanged.**

The headline number — a jump from 40 thousand to 4.2 million per second — is the kind of result that only shows up when you're eliminating work that was being done for its own sake rather than for any actual queued item.

## The Trade-Off

Worth noting: this isn't a pure win. Dense flushes where every per-CPU workqueue is active show no improvement on per-CPU workqueues, and unbound workqueues regress by 15–20% in that scenario. The optimization targets the common case — flushing something that hasn't been used much, or at all — and pays a small penalty when you're legitimately saturating every queue.

For filesystem workloads, that trade is clearly favorable. XFS forcing logs and flushing the CIL workqueue is the exact pattern that benefits, since the vast majority of flushes on a large machine are touching mostly idle queues.

The optimization lands in Linux 7.4, which is already picking up a batch of other performance work.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-Workqueue)

---

**Source:** [Linux 7.4 Workqueue Changes Bring A '10 To 100 Times Faster' Optimization](https://www.phoronix.com/news/Linux-7.4-Workqueue)
