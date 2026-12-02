---
type: "source"
kind: "paper"
title: "CONTINUITY: Security-Context Contracts for Composable LLM Agent Controls"
author: ["Zheng, Chris","Yang, Geng"]
issued: 2026-09-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.05269"
doi: "10.48550/arXiv.2609.05269"
arxiv: "2609.05269"
accessed: 2026-10-16
license: "arXiv HTML labels CC BY-SA 4.0; manuscript header says CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CONTINUITY: Security-Context Contracts for Composable LLM Agent Controls

## Provenance

Imported from dot escher 2026-10-16/CONTINUITY - Security-Context Contracts for Composable LLM Agent Controls.md; draft reader: gpt-6.1-sol. Original v1 conformance evaluation and implementation boundaries (§§7.4, 8, 12) checked. The arXiv registry dates v1 September 4, while the manuscript header says September 5; wrapper licence CC BY-SA 4.0 differs from header CC BY 4.0. [Read-edition source](https://arxiv.org/html/2609.05269v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

ZAST.AI cofounders Chris Zheng (chief researcher) and Geng Yang (CEO) evaluate their own security architecture. Commercial stake; no funding disclosure established.

## Facts

- Authors report "no harmful effect" in 2,560 designed attacks; all 700 benign tasks completed and 200 ambiguous tasks escalated (§8.2, Table 2). As of 2026-10-16; original source. ^f1
- Implementation account: "no LLM is invoked" (§12); effects and nonce/idempotency state are simulated in memory (§7.4). This tests control conformance, not deployed-agent attack frequency. As of 2026-10-16; original source. ^f2
- Assurance boundary: Python is "not mechanically verified" (§12); abstract proofs assume trusted roots, validators and complete mediation (§5.5). As of 2026-10-16; original source. ^f3

## Views

Zheng and Yang advocate preserving authorization context through every transformation and final effect, not merely signing outputs (§13). ^v1

## Summary

CONTINUITY binds approval context to transformations and final effects, aiming to prevent individually valid controls from composing into unauthorized action. Its implementation assumes an adversarial planner and tests synthetic fault instances in an in-memory simulated world. Perfect attack containment, benign completion and ambiguous-task escalation therefore measure conformance of the modeled control pipeline. No LLM participates in that test, so these figures do not estimate real-agent attack incidence or operational harm prevention. The proofs concern an abstract model; correct context capture, validators, durable effect handling and complete mediation remain crucial assumptions for a deployed implementation.

## Key numbers

2,560 attack instances (32 fault templates × four domains × 20 variations), 700 benign tasks and 200 ambiguous tasks (§§8.1–8.2).

## Methods and limits

Python is not mechanically verified; code not independently inspected or executed. Shared deterministic schemas, simulated effects and trusted roots limit transfer to production systems.
