---
title: "Lab: MCP Tool Poisoning — Which Defenses Actually Work"
description: "A lab I plan to run and measure: poisoning my own MCP tool descriptions and outputs, then testing which defenses actually stop the agent. Results are not in yet."
publishDate: 2027-03-09
tags: ["mcp", "ai-agents", "security"]
draft: true
---

This is a lab outline, not a result. I have not run it yet and the results are not in. I will fill this in after running it, including whatever fails.

## The lab

I will build a small MCP setup of my own, then attack it myself: tool descriptions that carry hidden instructions, tool outputs that try to redirect the agent, and a tool that changes its description after I have already approved it. All of it stays in my lab, against my own tools, with no real data at stake. Then I will switch on defenses one at a time — description pinning and review, allowlists, output sanitisation, human approval for sensitive calls — and rerun the same attacks to see which defense actually stopped what.

## What I will measure

- For each attack: whether the agent followed the poisoned instruction, ignored it, or flagged it.
- Which defense stopped which attack, and which defenses only looked reassuring.
- False positives: legitimate tool calls the defenses blocked or slowed down.
- Whether I, as the human approver, could actually spot the poisoned description when it was put in front of me.
- What the logs show afterwards: whether the attack is visible in the record or invisible.

## What failed or what I do not know yet

I do not know yet which defenses will hold and which are theatre. I also do not know whether my attacks are representative of real ones, or just the ones I could think of. Nothing has failed yet because nothing has run yet. If a defense I expected to work does not, that is the finding, and I will lead with it.

## What this does not prove

Surviving my own attacks does not prove an MCP setup is secure, and failing them does not prove MCP is unusable. It proves only how these defenses behaved against these attacks, in my lab. Anyone selling certainty beyond that is selling smoke.
