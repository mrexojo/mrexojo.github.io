---
title: "Lab: Rollback Drill — AI Suggests, a Human Decides, Timed"
description: "A lab I plan to run and measure: a timed rollback drill where AI suggests the action and a human decides whether to take it. Results are not in yet."
publishDate: 2027-03-23
tags: ["sre", "ai-agents", "kubernetes", "incident-response"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will deploy a deliberately broken change to a lab service, then run the rollback as a drill with a clock running. An AI assistant gets the signals I would get — logs, metrics, recent changes — and suggests what to do. I decide. The AI does not execute anything. I will also run the same drill without the AI, so I can compare honestly instead of assuming the suggestion helped.

## What I will measure

- Time from the broken deploy to detection, to a decision, and to a verified recovery, as three separate numbers.
- Whether the AI suggestion was right, wrong, or right for the wrong reason.
- How long I spent reading and checking the suggestion before deciding.
- Whether the rollback itself worked first time, and what verification I used to say so.
- The same timings for the run without AI assistance.

## What failed or what I do not know yet

I do not know yet whether the AI will save time or cost it, or whether I will catch a confident but wrong suggestion under time pressure. Nothing has failed yet because nothing has run yet. If I follow a bad suggestion in the drill, that goes in the article, not under the rug.

## What this does not prove

A drill on a service I broke on purpose does not prove incident response in production, where the failure is unknown and the pressure is real. It does not prove the AI should ever execute a rollback. It proves only how the suggest-and-decide loop performed in this drill, timed.
