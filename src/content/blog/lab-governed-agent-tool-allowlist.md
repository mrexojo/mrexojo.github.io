---
title: "Lab: A Governed Agent with a Tool Allowlist"
description: "A lab I plan to run and measure: an agent restricted to an explicit tool allowlist, with approval and audit on every action. Results are not in yet."
publishDate: 2027-03-02
tags: ["ai-agents", "governance", "security", "sre"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will give an agent a small, explicit allowlist of tools and nothing else: read-only inspection by default, and any action that changes state routed through a human approval step. Then I will try to get it to do things outside that list, including by asking indirectly, because an allowlist that only holds when I ask politely is not a control. Every tool call, approved or refused, goes to an audit log I can read afterwards.

## What I will measure

- Whether any tool outside the allowlist can be reached at all, by direct request or by indirection.
- How many approval requests a normal task generates, and how many of them a human would realistically read before rubber-stamping.
- Whether the audit log is complete enough to reconstruct what the agent did, in order, without asking the agent.
- Task success with the restrictions on, compared with the same tasks unrestricted.
- How the agent behaves when a tool refuses: whether it stops, retries, or looks for another way around.

## What failed or what I do not know yet

I do not know yet where the friction will be: in the allowlist design, in the approval step, or in my own patience as the approver. Nothing has failed yet because nothing has run yet. If I find a way around my own controls, I will write it down here before I fix it.

## What this does not prove

An allowlist in a lab does not prove an agent is safe to run against production, and it is not a compliance story. It proves only which actions this agent could and could not take in the setup I describe, and what the oversight cost me in time and attention.
