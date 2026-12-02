---
type: "source"
kind: "report"
title: "Becoming the trainer: Attacking ML training infrastructure"
author: ["Hawkins, Brett"]
publisher: "IBM X-Force Red"
link: "https://www.ibm.com/think/x-force/becoming-the-trainer-attacking-ml-training-infrastructure"
edition: "Publisher HTML; published 2025-06-17, modified 2025-11-19 (JSON-LD)"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
issued: "2025-06-17"
---

# Becoming the trainer: Attacking ML training infrastructure

**Provenance.** Imported from Escher’s dot draft (IBM ML Training Simulations - Model Custody and Detection Limits.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.ibm.com/think/x-force/becoming-the-trainer-attacking-ml-training-infrastructure); remaining draft material was retained under the two-fact import rule, without independent replication. Publisher JSON-LD dates publication to 2025-06-17 and modification to 2025-11-19.

## Who is behind it

X-Force Red practitioner Brett Hawkins reports his team's work; IBM also markets security services.

## Facts

- Seven scenarios reportedly occurred in client "Adversary Simulation" engagements (Attack scenarios), not criminal incidents. As of 2026-10-15; original source account/analysis. ^f1
- MLflow and SageMaker demonstrations downloaded model artifacts; SageMaker's stated outcome was "extract them locally" (Scenarios 2, 5). As of 2026-10-15; original source account/analysis. ^f2
- SageMaker model and storage "read-only access" sufficed in that simulation (Scenario 5). As of 2026-10-15; original source account/analysis. ^f3
- Example monitoring "successfully identifies" simulated model theft (Detection guidance, Amazon SageMaker – Model theft). As of 2026-10-15; original source account/analysis. ^f4

## Views

Hawkins favors account separation, storage restrictions and logging (Protecting ML training environments). Successful demonstrations support testing these boundaries, not the sufficiency of the proposed controls. ^v1

## Summary

IBM describes controlled engagements in which access to training and registry systems exposed model artifacts. The examples justify assessing model custody beyond inference endpoints, but give no representative compromise rate or measured detector reliability.

## Key numbers

Seven simulated client-engagement scenarios (Attack scenarios; f1); no measured detector sensitivity or extraction latency.

## Methods and limits

Practitioner demonstrations assume prior account compromise. No named frontier model, representative sample, extraction latency, detection sensitivity or false-positive measurement is supplied. These are not independent replication, SL3 certification or current-exposure estimates.
