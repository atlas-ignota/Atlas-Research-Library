---
type: "source"
kind: "webpage"
title: "Foundry Models lifecycle and support policy"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Foundry Models lifecycle and support policy

**Provenance.** Official policy page marked updated July 24, 2026; read lifecycle, emergency, upgrade and fine-tune sections.

**Who is behind it.** Cloud provider describing intended service behavior.

## Facts

- Microsoft reserves "an emergency retirement with shortened notice" for compliance/security issues (“Security-driven retirements”). As of October 15, 2026; original policy. ^f1
- Ordinary retirement returns "410 Gone". Standard deployment types support automatic upgrades; provisioned deployments require manual migration (“Automatic upgrades,” lifecycle table). Same as-of; original documented behavior. ^f2
- Fine-tunes retire separately for training and deployment. Previously trained models remain deployable after training retirement; deployment retirement stops inference (“Fine-tuned models”). Quote: "two phases: training and deployment". Same as-of; original policy. ^f3

## Views

Microsoft recommends advance evaluation and migration; no measured completion is supplied. ^v1

## Summary

The service can stop an old version regardless of customer readiness, but continuity depends on deployment type. Fine-tune training retirement is not inference withdrawal.

## Key numbers

Normal active notices: at least 60 days for GA, 30 for preview; emergencies can shorten them (“When you receive active notifications”).

## Methods and limits

Policy documentation, no endpoint probes or emergency propagation times. A “NoAutoUpgrade” deployment stops at retirement rather than preserving the retired version.
