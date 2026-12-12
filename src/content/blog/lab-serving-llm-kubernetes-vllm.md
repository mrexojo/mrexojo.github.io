---
title: "Lab: Serving an LLM on Kubernetes — Cold Start and GPU Memory, Measured"
description: "A lab I plan to run and measure: serving an LLM on Kubernetes with vLLM, recording cold start and GPU memory. Results are not in yet."
publishDate: 2027-02-02
tags: ["kubernetes", "ai-infrastructure", "vllm", "llm-serving"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will serve an open-weights LLM with vLLM on Kubernetes, starting from a cold start: no warm pod, no cached weights assumed, and no request served before I start the clock. I will write down the exact model, image, GPU, and node setup I use, so the run can be repeated or challenged.

## What I will measure

- Time from pod creation to the first successful token, split into scheduling, image pull, weight loading, and engine startup.
- GPU memory reserved and actually used at startup, under load, and after load stops.
- Latency and throughput under a load profile I define before the run, not after seeing the numbers.
- What happens on a restart: whether the second start is faster, and why.

## What failed or what I do not know yet

I do not know yet which stage will dominate the cold start, or how much GPU memory headroom I will need to leave to stay stable. Nothing has failed yet because nothing has run yet. When it does, I will record the failure here instead of quietly fixing it and pretending it never happened.

## What this does not prove

One model, on one cluster, on one GPU does not prove production readiness, a service level, or a cost. It proves only what I measured, in the setup I describe. Anything beyond that would be selling smoke, and I am not doing that here.
