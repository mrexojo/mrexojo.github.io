---
title: "Governed agents"
description: "Identity and least-privilege permissions, tool limits, auditable logging, evaluations and a human brake where it matters."
tech:
  - Kubernetes
  - GitHub Actions
  - HashiCorp Vault
  - Snyk
  - SonarQube
order: 2
publishDate: 2026-07-04
---

## The problem this solves

An agent without identity, permissions or logging cannot be governed. Every tool call is a privilege, every action is hard to explain afterwards, and nobody can say where a human should have stopped it. Teams adopt agents for speed and then discover they cannot answer the basic questions: who did this, with what access, and who approved it?

## What the engagement looks like

Each agent gets an identity, with least-privilege permissions for the tools and data it can reach, issued and revoked like any other credential. Tool limits define what an agent may call, with which arguments, and what it may never do. Auditable logging records every agent action so it can be reviewed and explained. Evaluations check agent behaviour before changes reach production, and a human brake — approval by a person — applies where the decision matters. The work is aligned with transparency and AI literacy in Regulation (EU) 2024/1689, so teams know what the agent does, what it can access and who is responsible.

## Typical deliverables

- An agent identity and permission model, with least-privilege access to tools and data.
- Tool allow-lists and limits, enforced in the platform rather than in prompts.
- Auditable logging and a review routine for agent actions.
- Evaluation checks and human approval steps where they matter.
- Documentation for the team and for AI literacy: what the agent is, what it can do, and where a human stays in control.

## Who this is for

Teams putting agents into production — or being asked to — who need to show how an agent is controlled, not just what it can do. Backed by AWS Security Specialty certification, with the access and audit discipline from delivery pipelines built and secured in regulated environments, including Orange Bank and Santalucía.
