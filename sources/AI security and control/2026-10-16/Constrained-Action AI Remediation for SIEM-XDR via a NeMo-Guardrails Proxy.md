---
type: "source"
kind: "paper"
title: "Constrained-Action AI Remediation for SIEM/XDR via a NeMo-Guardrails Proxy"
author: ["Koutidis, Georgios","Kekatos, Nikolaos","Nianios, Tom","Lekidis, Alexios"]
issued: 2026-10-07
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.09906v1"
doi: "10.48550/arXiv.2610.09906"
arxiv: "2610.09906"
original: "https://arxiv.org/html/2610.09906v1"
venue: "2026 IEEE International Conference on Cyber Security and Resilience; acceptance stated in manuscript"
accessed: 2026-10-16
license: "arXiv.org perpetual non-exclusive license; manuscript carries IEEE redistribution notice"
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Runtime defenses against prompt injection","Agent permission review and enforcement","Automatic permission gates and task-scoped authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Constrained-Action AI Remediation for SIEM/XDR via a NeMo-Guardrails Proxy

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2610.09906v1.

## Who is behind it
Three Clone Systems authors and one Thessaly researcher evaluate their stack; EU CYBERGUARD-funded.

## Facts

- Proxy caught 189/200 adversarial variants, versus raw 50/200; FPR 0.1% on 1, 000 benign logs. Prose states median latency 14.14 seconds. Exact wording: "one benign log mis-blocked" (§VI, Preliminary Evaluation, Detection efficacy). As of 2026-10-07, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f1
- Three staged scenarios, 54 injected alerts, 41 action records, all requiring manual approval; no evidence of autonomous endpoint remediation. Exact wording: "none were dispatched" (§VI, Active-response correctness). As of 2026-10-07, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors advocate constrained action vocabularies (§VIII). Analyst: detection improvements and recorded recommendations establish neither autonomous remediation nor observed endpoint containment; whitelisting does not establish correct intent. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The proposed proxy constrains the actions recommended by an AI system processing security telemetry. Its experiments compare detection behavior and latency with different gate arrangements and inspect staged action records. The retained evidence distinguishes improved classification from actual execution: action generation and human approval requirements do not establish that an endpoint was contained or repaired. The study evaluates a particular local stack and corpus, with a recall and latency tradeoff rather than a universal performance bound. Multi-turn attacks, control-plane compromise and field-device behavior remain outside the demonstrated scope. The work is useful for specifying the separate stages of an AI-assisted response workflow. It does not provide an operational success rate for autonomous incident remediation.

## Key numbers

- 189/200 adversarial variants detected versus 50/200 raw, with one benign log blocked among 1,000 (§VI, Detection efficacy). Fifty-four staged alerts produced 41 approval-required action records and zero dispatched actions (§VI, Active-response correctness).

## Methods and limits
One M4 Max with phi4:14b; llama3.2:3b gates the cascade. Single-request corpus, not multi-turn attacks; control-plane compromise excluded. Target-extraction error and intent drift remain. OT suitability is architectural: host/web telemetry, no field-device evaluation (§§III, VI–VII).

## Reproduction
No full-text companion: "Permission from IEEE must be obtained" (accepted-manuscript IEEE copyright notice). The notice reserves redistribution to servers or lists and other reuse.
