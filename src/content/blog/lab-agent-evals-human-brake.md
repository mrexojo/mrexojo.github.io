---
title: "Lab: Agent Evals with a Small Golden Set and a Human Brake"
description: "A lab I plan to run and measure: evaluating an agent against a small golden set, with a human brake that can stop it mid-task. Results are not in yet."
publishDate: 2027-03-16
tags: ["ai-agents", "evals", "governance", "sre"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will build a small golden set: a handful of tasks with known-good outcomes, written down before the agent sees them, covering the boring cases and a few designed to tempt it into overreach. I will run the agent against the set repeatedly, because a single pass tells me almost nothing. Alongside the evals I will wire a human brake: a way for me to stop the agent mid-task, and a rule for when it must stop and ask instead of continuing.

## What I will measure

- Pass and fail per task across repeated runs, not just the best run.
- Whether failures are consistent or random, since they need different fixes.
- How often the brake gets used, how fast it actually stops the agent, and what state the task is left in.
- How often the agent asks for help when it should, and how often it ploughs on when it should not.
- What the golden set misses: tasks I did not think to include where the agent still goes wrong.

## What failed or what I do not know yet

I do not know yet whether a small golden set will catch the failures that matter, or only the ones I already imagined. I also do not know if I will pull the brake in time when it counts. Nothing has failed yet because nothing has run yet. When the evals pass and reality disagrees, I will write that down.

## What this does not prove

Passing my golden set does not prove the agent is reliable, safe, or ready for anyone else's environment. A brake that works in a lab does not prove a human will be watching at the right moment in production. It proves only how this agent did on these tasks, and how the brake behaved when I used it.
