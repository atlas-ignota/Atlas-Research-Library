---
type: "source"
kind: "paper"
title: "IsolateGPT: An Execution Isolation Architecture for LLM-Based Agentic Systems"
author: ["Wu, Yuhao","Roesner, Franziska","Kohno, Tadayoshi","Zhang, Ning","Iqbal, Umar"]
issued: "2024-03-08"
publisher: "arXiv"
link: "https://arxiv.org/abs/2403.04960"
doi: "10.14722/ndss.2025.241131"
arxiv: "2403.04960"
edition: "arXiv v2, January 30, 2025; NDSS 2025; first arXiv version March 8, 2024"
original: "https://arxiv.org/html/2403.04960v2"
accessed: "2026-10-20"
license: "CCBY4.0"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# IsolateGPT: An Execution Isolation Architecture for LLM-Based Agentic Systems

**Provenance.** Imported from dot escher's IsolateGPT - An Execution Isolation Architecture for LLM-Based Agentic Systems.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Preserve different outcomes: 20.2% attack success versus 7.6% permission-dialog appearance. Do not claim 100% prevention. Omit the automatic-permission performance claim unless separately read.

**Who is behind it.** University authors propose and evaluate their own IsolateGPT prototype; no independent deployment audit or funding statement checked.

## Facts

- The attack evaluation extends an existing benchmark to 1,598 attacks and resets system state after each attack. Exact excerpt: "bringing the total to 1,598" (SectionV-A, benchmark setup). As of 2025-01-30 v 2; Original author report or experiment; not independently replicated. ^f1
- VanillaGPT attack success is 20.2%, while IsolateGPT’s 7.6% is permission-dialog appearance, with warnings in all such dialogs; completion depends on user permission. Exact excerpt: "the permission dialog appeared for 7.6% on average" (SectionV-A 1, Overalltrends). As of 2025-01-30 v 2; Original author report or experiment; not independently replicated. ^f2
- Hub and spoke operators are non-LLM modules for deterministic exchange; the design does not simply rely on the same model to separate app contexts. Exact excerpt: "hub and spoke operators (colored in green) are non-LLM modules" (Figure 2 caption; SectionIV-A 1). As of 2025-01-30 v 2; Original author report or experiment; not independently replicated. ^f3

## Views

- Wu and colleagues: Execution isolation plus permission mediation can support safer app collaboration. Reasoning: Non-LLM operators separate processes and contexts; benchmark warnings still require user decisions. Confidence/limits: Not quantified. ^v1

## Summary

IsolateGPT separates a trusted hub from app spokes and mediates cross-app communication through deterministic operators and user permissions. In 1,598 benchmark attacks, 20.2% succeed against VanillaGPT. IsolateGPT’s 7.6% measure is permission-dialog appearance, with a warning in each case; it is not an equivalent residual attack-success measure or universal prevention rate. User consent remains part of the security boundary. This supplies implemented cross-app isolation evidence, while the experiments do not demonstrate containment of a deliberately rogue trusted model or realistic compliance with warnings.

## Key numbers

- The attack evaluation extends an existing benchmark to 1,598 attacks and resets system state after each attack. (SectionV-A, benchmark setup).
- VanillaGPT attack success is 20.2%, while IsolateGPT’s 7.6% is permission-dialog appearance, with warnings in all such dialogs; completion depends on user permission. (SectionV-A 1, Overalltrends).

## Methods and limits

Selected architecture caption, Section IV-A 1 and Section V-A benchmark/result prose read. No code, logs, figures, case-study reproduction, performance-consent assumptions or replication checked.

## Other versions and related editions

- https://www.ndss-symposium.org/wp-content/uploads/2025-1131-paper.pdf
- https://doi.org/10.14722/ndss.2025.241131
- https://arxiv.org/abs/2403.04960v2
