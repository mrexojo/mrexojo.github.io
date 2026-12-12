---
title: "Lab: Sharing a GPU with Kueue — What Breaks First"
description: "A lab I plan to run and measure: sharing a GPU between workloads with Kueue quotas and queues, and finding what breaks first. Results are not in yet."
publishDate: 2027-02-23
tags: ["kubernetes", "ai-infrastructure", "kueue", "gpu"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will put more than one GPU workload on the same cluster and use Kueue to decide who runs, who waits, and who gets preempted. I will set quotas and queues before the run, then submit competing workloads on purpose: a long-running job, a burst of short jobs, and a workload that asks for more than its quota. The point is not to show that sharing works. The point is to find what breaks first when it does not.

## What I will measure

- Waiting time per workload from submission to admission, and from admission to actually running.
- Whether quotas are respected when demand exceeds capacity, and what happens to the workload that loses.
- Preemption behaviour: who gets evicted, how cleanly, and whether the evicted work can resume.
- GPU utilisation while workloads wait, because a fair queue that leaves the GPU idle is not a win.
- What the operator sees: whether the queue state explains itself, or whether I have to go digging.

## What failed or what I do not know yet

I do not know yet whether the first problem will be fairness, starvation, preemption, or my own quota design. Nothing has failed yet because nothing has run yet. When something breaks, I will describe the break before I describe the fix.

## What this does not prove

Sharing a GPU in a lab does not prove multi-tenancy for a team, let alone for paying customers. It says nothing about isolation, security boundaries, or chargeback. It proves only how Kueue handled the contention I created, in the setup I describe.
