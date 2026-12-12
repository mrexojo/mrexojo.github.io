---
title: "Lab: AI Observability — Which Signals Actually Alert"
description: "A lab I plan to run and measure: which AI observability signals actually alert when an LLM service degrades, and which stay silent. Results are not in yet."
publishDate: 2027-03-30
tags: ["observability", "sre", "ai-infrastructure", "llm-serving"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will run an LLM service with the usual signals collected — latency, error rate, queue depth, GPU memory and utilisation, token throughput, and output-quality checks where I can define them — then degrade it on purpose in distinct ways: slow responses, failing requests, a saturating queue, and answers that get worse while every infrastructure metric stays green. For each failure I will record which signal fired first, which fired late, and which never fired at all.

## What I will measure

- Time from each injected failure to the first alert that names it, per signal.
- Signals that stayed silent during a failure they were supposed to catch.
- False alerts during healthy load, because an alert nobody trusts is not an alert.
- Whether quality degradation is visible in any signal I collect, or only in the outputs themselves.
- What it costs to collect and store these signals, in volume and in my time tuning thresholds.

## What failed or what I do not know yet

I do not know yet which signals will earn their place and which are dashboard decoration. My suspicion is that quality is the blind spot, but a suspicion is not a measurement. Nothing has failed yet because nothing has run yet. When a failure goes unnoticed by my own alerts, I will say so plainly.

## What this does not prove

Alerts that fire in my lab do not prove an observability setup works for a production service with real users and real failure modes. It does not prove any vendor or tool is the answer. It proves only which signals caught which injected failures in the setup I describe.
