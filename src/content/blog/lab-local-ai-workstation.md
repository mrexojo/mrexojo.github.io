---
title: "Lab: Local AI on a Workstation — What Fits and What Does Not"
description: "A lab I plan to run and measure: which local AI workloads genuinely fit on a workstation, and where the limits show up. Results are not in yet."
publishDate: 2027-04-06
tags: ["local-ai", "ai-infrastructure", "llm-serving", "workstation"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will run local AI workloads on a workstation — chat and coding assistance, embeddings, and document question-answering over my own files — and find where it stops being useful. I will state the exact hardware and model choices I test, including quantisation, so nobody has to guess whether their machine is comparable. The question is not whether a model loads. The question is whether it is fast and good enough that I would actually use it instead of reaching for a hosted service.

## What I will measure

- Memory used per model and quantisation, and what else on the machine has to close to make room.
- Response latency and token throughput for interactive use, not just a benchmark number.
- Quality on tasks I define in advance, judged against the answers I would accept from a hosted model.
- Power draw, heat, and noise under sustained load, because a workstation sits next to a person.
- Where it breaks: context length, concurrent use, or a task type the local model simply cannot do well.

## What failed or what I do not know yet

I do not know yet whether the limit will be memory, speed, or answer quality, or whether the honest answer is that it fits for some tasks and not others. Nothing has failed yet because nothing has run yet. If the conclusion is that local is not worth it for my use, I will publish that instead of dressing it up.

## What this does not prove

What fits on my workstation does not prove what fits on yours, and a good local setup does not prove privacy or compliance on its own. It does not prove local AI replaces hosted models in general. It proves only what ran acceptably on the hardware I describe, for the tasks I tested.
