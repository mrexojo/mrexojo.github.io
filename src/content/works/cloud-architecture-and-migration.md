---
title: "Inference platform, ready for production"
description: "vLLM/KServe on EKS/GKE, GPU Operator, Kueue, autoscaling by inference metrics and cost per token. A 2-3 week review or a bounded build."
tech:
  - vLLM
  - KServe
  - Kubernetes
  - EKS
  - GKE
  - GPU Operator
  - Kueue
order: 1
publishDate: 2026-07-01
---

## The problem this solves

LLM inference fails in predictable ways in production: GPU capacity that is either idle or exhausted, queues that grow without a clear signal, latency that drifts, and a bill nobody can explain per token. A model that works in a notebook is not a platform, and the gap usually shows up when real traffic arrives.

## What the engagement looks like

There are two formats. A 2-3 week review measures the inference setup you already have: GPU utilisation, queueing, latency, failure modes, access and observability, and cost per token. A bounded build puts the platform in place: vLLM or KServe on EKS/GKE, GPU Operator, Kueue for GPU sharing and queueing, and autoscaling driven by inference metrics — queue depth, latency and tokens per second — not just CPU. The platform work builds on migrations I have delivered, including AWS EKS to GCP GKE.

## Typical deliverables

- vLLM or KServe serving on EKS/GKE, with GPU Operator and Kueue for GPU sharing and queueing.
- Autoscaling driven by inference metrics: queue depth, latency and tokens per second.
- GPU cost measured as cost per token, with the assumptions written down so the number can be checked.
- Observability for inference: latency, errors, queueing, GPU utilisation and saturation, with alerts tied to SLOs.
- Failure modes tested before production: GPU node loss, model rollout, traffic spikes and quota limits, with a documented recovery path for each.
- Handover documentation and a working session with the team that will run it.

## AI infrastructure readiness

Before building, the review assesses compute and GPU requirements, storage and networking, access controls, observability and cost per token, and produces a prioritised assessment before committing to build. This extends my cloud and platform work into AI infrastructure and operations, backed by the [NVIDIA NCA-AIIO certification](/certifications/).

## Who this is for

Engineering teams and platform leads who need LLM inference to run reliably on Kubernetes — and to be able to explain its cost, its limits and its failure modes before it reaches production.
