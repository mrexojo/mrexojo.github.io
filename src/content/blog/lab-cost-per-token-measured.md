---
title: "Lab: Cost per Token, Measured Instead of Estimated"
description: "A lab I plan to run and measure: the real cost per token from recorded usage and infrastructure time, instead of an estimate. Results are not in yet."
publishDate: 2027-02-09
tags: ["ai-infrastructure", "finops", "llm-serving", "cost"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will run a self-hosted LLM endpoint under a defined load profile and account for every token it processes, input and output counted separately. Before the run I will write down my estimate of the cost per token and how I derived it, so I can compare the estimate against the measurement instead of rewriting history afterwards. I will also record where each price I use comes from and the date I took it.

## What I will measure

- Input tokens, output tokens, and requests, counted at the endpoint, not guessed from the load generator.
- Infrastructure time actually consumed: GPU node time, plus the supporting services the endpoint needs to stay up.
- Cost per token with idle time included, and with idle time excluded, reported as two separate numbers.
- How the measured cost moves as utilisation changes across the load profile.
- The gap between my pre-run estimate and the measured figure, and which assumption caused it.

## What failed or what I do not know yet

I do not know yet how to allocate idle and shared costs in a way I would defend to someone else, or whether the token counts I can observe will match what a billing system would count. Nothing has failed yet because nothing has run yet. If the accounting does not reconcile, I will say so here rather than smoothing it over.

## What this does not prove

A measured cost per token in my setup does not prove self-hosting is cheaper than an API, or the reverse. It does not include the human cost of operating the thing unless I state that it does. It proves only what the tokens cost in the run I describe, under the assumptions I list.
