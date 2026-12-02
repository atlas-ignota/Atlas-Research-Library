---
type: "source"
kind: "post"
title: "Mitigating the risk of prompt injections in browser use"
author: ["Anthropic"]
issued: "2025-11-24"
publisher: "Anthropic"
link: "https://www.anthropic.com/news/prompt-injection-defenses"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mitigating the risk of prompt injections in browser use

**Provenance.** Original post read; chart downloaded and visually verified. Companion [[Claude Opus 4.5 System Card - institute windows and final-version limits]] describes the same browser evaluation, not independent replication.

**Who is behind it.** Product developer's internal adaptive evaluation, supporting Chrome expansion to Max beta.

## Facts

- Attacker receives “100 attempts per environment”; ASR divides by “attacks encountered by each model” (chart caption). Original internal Best-of-N evaluation, November 24, 2025. This is not cumulative any-success environment probability. ^f1
- Chart Opus 4.5 ASR/N: model only 8.0%/3,073; old safeguards 7.6%/3,003; improved safeguards “1.4%”/2,782. Bars and labels visually checked. Original developer results; prose rounds the last value to 1%. ^f2
- Improved-safeguard results: Sonnet 4 “2.0%”/2,870, Sonnet 4.5 1.9%/2,373, Haiku 4.5 2.4%/2,248 (same chart). Model family versions, not dated snapshot IDs. ^f3

## Views

- Anthropic regards remaining attacks as meaningful risk and recommends continuous expert red teaming (The path forward). ^v1

## Summary

Training, classifiers scanning untrusted context, and interventions guiding post-detection behavior all changed. The launch comparison reports product-stack safeguards, but navigation-dependent encounter counts differ. About three months from preview to beta is rollout cadence, not disclosure-to-fix time.

## Key numbers

100 adaptive attempts/environment; best chart rate 1.4%, not an exact 1%.

## Methods and limits

No production incident denominator, maintenance cost, per-environment compromise rate or independently verified final fix.
