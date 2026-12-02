---
type: "source"
kind: "report"
title: "Beyond the Hype: A Benchmark Study of AI Agents in the SOC"
author: ["Baron, Hillary"]
issued: "2025-10-06"
publisher: "Cloud Security Alliance"
link: "https://cloudsecurityalliance.org/artifacts/a-benchmark-study-of-ai-agents-in-the-soc"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["AI assistance for security incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond the Hype: A Benchmark Study of AI Agents in the SOC

**Provenance.** Read primary report, methods/results/appendix; charts pp. 10–11 visually checked. [PDF](https://40120329.fs1.hubspotusercontent-na1.net/hubfs/40120329/Beyond%20the%20Hype%20-%20A%20Benchmark%20Study%20of%20AI%20Agents%20in%20the%20SOC%2020251006.pdf). Full text unavailable: “the draft may not be redistributed” (p. 2).

**Who is behind it.** CSA research by Hillary Baron, contributor Kurt Seifried; Dropzone sponsors/evaluates its product (p. 3). Not independent vendor validation.

## Facts

- 148 participants randomized to Dropzone findings versus manual GuardDuty/Sentinel; same two simulated escalations in fixed order (pp. 6, 8). Original October 2025 experiment. ^f1
- “average time” (p. 11), AI/manual: ^f2

| Investigation | Mean minutes | Required-action accuracy |
|---|---:|---:|
| AWS S3 access |just under 58/105|97%/68%|
| Entra failed logins |30/78|85%/63%|

- Accuracy asks whether “further action” is required (p. 10). Gains are 29/22 percentage points; 45%/61% shorter times (p. 11). Original 2025 results. ^f3

## Views

- CSA interprets smaller completeness decline as fatigue resistance (p. 12); fixed task order cannot isolate fatigue. ^v1

## Summary

Controlled escalated-alert assistance, not live containment.

## Key numbers

See table; 148 total participants.

## Methods and limits

No arm counts, recruitment details, timing instrumentation, dispersion or significance tests disclosed. Completeness is keyword presence across seven modeled steps (p. 12).
