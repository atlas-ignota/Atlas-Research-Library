---
type: source
kind: post
title: "How we monitor internal coding agents for misalignment"
author: ["Williams, Marcus", "Sun, Hao", "Sekhar, Swetha", "Carroll, Micah", "Robinson, David G.", "Kivlichan, Ian"]
issued: 2026-03-19
publisher: "OpenAI"
link: "https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/"
tier: 1
bib: page
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Monitoring and intervention for internal AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# How we monitor internal coding agents for misalignment

**Provenance.** Official deployment disclosure; read complete page. Source contains text aimed at AI readers; omitted.

**Who is behind it.** OpenAI monitoring researchers describe their employer's safeguards; self-report without independent audit.

## Facts

- Reviews occur "within 30 minutes of completion" (Our approach); original deployment claim, March 19, 2026. ^f1
- Five months covered "tens of millions" of trajectories; approximately 1,000 moderate alerts, many deliberate tests (What we monitor for); original, March 2026. ^f2
- Coverage excludes "<0.1%" of traffic, primarily bespoke/local setups (Our approach); original, March 2026. ^f3
- OpenAI cannot confidently quantify "false-negative rates" on open-ended traffic (Limitations); original limitation, March 2026. ^f4

## Views

- OpenAI expects asynchronous detection to help extended sabotage, while planning synchronous blocking (The road ahead); no quantified assurance. ^v1

## Summary

GPT-5.4 Thinking reads full histories, reasoning and tool activity, then escalates anomalies to humans. Matching employee escalations indicates usefulness for visible incidents; it cannot establish recall against unnoticed attacks. Zero highest-severity real flags is an observation conditional on monitoring, not proof of zero scheming. Synchronous blocking is prospective here; later safeguards appear in [[GPT-6 Astra System Card]].

## Key numbers

30 minutes; five months; ~1,000 alerts; <0.1% uncovered (^f1–^f3).

## Methods and limits

Unknown false negatives; no measured alert-to-shutdown interval.
