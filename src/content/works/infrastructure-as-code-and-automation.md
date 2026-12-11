---
title: "Reliability & recovery"
description: "SLO, observability, incidents and proven restoration for cloud and AI platforms. What is demonstrated, not what is promised."
tech:
  - Terraform
  - Kubernetes
  - GitHub Actions
  - Ansible
order: 3
publishDate: 2026-07-02
---

## The problem this solves

A platform is only as reliable as its last proven recovery. SLOs nobody watches, alerts nobody trusts and runbooks nobody has tested all fail the same way: at the worst moment. For AI platforms the stakes are the same, with GPU capacity and model serving added to the list of things that can break.

## What the engagement looks like

SLOs are defined with the team, and alerts are tied to them so paging means something. Observability shows latency, errors, saturation and — for AI workloads — cost per token, so the team can see a problem before users report it. Incident practice covers roles, communication and decisions, so the next incident is handled rather than improvised. And recovery is proven by testing it: restore from backup, rebuild from Terraform, fail over — demonstrated, not assumed.

## Typical deliverables

- SLOs and alerting tied to them, with the thresholds and the reasoning behind them written down.
- Observability for the platform: latency, errors, saturation and cost per token for AI workloads.
- Incident roles, communication and runbooks the team has actually used.
- A tested restoration procedure, with the evidence from the test and the gaps it found.
- Handover documentation and a working session with the team that will run it.

## Who this is for

Engineering teams and platform leads who want reliability they can show, not just promise. The recovery work builds on infrastructure I have defined in Terraform — including full infrastructure as code for a globally available platform at Telefónica Foundation, and Terraform modules for a Salesforce DevOps platform at Copado — so restoration is a rebuild, not a hope. I am a HashiCorp Terraform Certified Associate.
