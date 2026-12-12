---
title: "Lab: Autoscaling Inference by Queue Depth, Not CPU"
description: "A lab I plan to run and measure: autoscaling an inference service on queue depth instead of CPU, and recording what actually happens. Results are not in yet."
publishDate: 2027-02-16
tags: ["kubernetes", "ai-infrastructure", "autoscaling", "llm-serving"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will put an inference service on Kubernetes under a load profile with a deliberate spike, and scale it on queue depth: the number of requests waiting, not CPU. CPU is a weak signal for GPU inference, and I want to see whether queue depth reacts early enough to matter, or whether cold start eats the benefit. I will run the same profile against a CPU-based setup as a comparison, with the thresholds written down before either run.

## What I will measure

- Queue depth, replica count, and time from spike start to new replicas actually serving.
- Request latency during the spike, including the requests that waited, timed out, or were rejected.
- How often the scaler flaps: scaling up and down repeatedly instead of settling.
- GPU capacity left idle after the spike, and how long scale-down takes to release it.
- The same measurements for the CPU-based comparison, under the same load.

## What failed or what I do not know yet

I do not know yet whether the queue signal will be stable enough to scale on, or whether replica startup will be so slow that the queue drains before help arrives. Nothing has failed yet because nothing has run yet. If queue-depth scaling loses to CPU scaling in my setup, I will publish that too.

## What this does not prove

One load profile on one service does not prove a scaling strategy for production traffic, which is spikier and less polite than my generator. It does not prove anything about cost until I account for the idle capacity. It proves only how these two signals behaved in the runs I describe.
