---
title: "Lab: Cluster Incident Drill — Time to Recover"
description: "A lab I plan to run and measure: breaking my own Kubernetes cluster in controlled ways and timing how long recovery actually takes. Results are not in yet."
publishDate: 2027-04-20
tags: ["kubernetes", "sre", "incident-response", "cka"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will break my own lab cluster in controlled ways — a dead node, a misconfigured service, a workload that cannot schedule, a certificate or DNS problem — one fault at a time, with a clock running from the moment the fault lands. No runbooks open in advance beyond what I would realistically have to hand. This is the CKA-style troubleshooting I claim I can do, tested against a timer instead of asserted.

## What I will measure

- Time to detect, time to diagnose, and time to recover, recorded separately for each fault.
- The wrong turns: hypotheses I chased that were not the cause, and how long each one cost me.
- Which commands and signals actually found the fault, and which output misled me.
- Whether recovery was complete or partial, and how I verified it.
- How the times change on a second run of the same fault, because a drill you have memorised measures memory, not skill.

## What failed or what I do not know yet

I do not know yet which fault will take me longest, or whether my diagnosis will be systematic or lucky. Nothing has failed yet because nothing has run yet, except that the cluster will fail on purpose. If I get stuck on a fault, the stuck time goes in the article, not just the recovery.

## What this does not prove

Recovering my lab cluster does not prove I can recover yours, and a drill with one fault at a time does not prove anything about a real incident with several at once. It does not certify anything by itself. It proves only how long these recoveries took me, in this cluster, on the day I ran them.
