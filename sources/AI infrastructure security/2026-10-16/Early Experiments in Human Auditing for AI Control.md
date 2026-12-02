---
type: "source"
kind: "post"
title: "Early Experiments in Human Auditing for AI Control"
author: ["Yudelson, Joey", "Shlegeris, Buck"]
issued: "2025-01-23"
publisher: "LessWrong / AI Alignment Forum"
link: "https://www.lesswrong.com/posts/2CJyfgaJQk8pyRSCp/auditing-1"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Early Experiments in Human Auditing for AI Control

**Provenance.** Actual human-auditor pilot found through AI-control citation searches. Read the full primary post, including Setup/Results/Conclusion; byline Joey Yudelson and Buck, identified by linked author profile as Buck Shlegeris. Linked problem download is now404; charts were not numerically digitized. Page bibliography, no identifier.

**Who is behind it.** MATS Winter2024–25 project with Redwood's Buck Shlegeris, directly invested in developing control protocols. Eleven MATS/Constellation volunteers, paid participation and a winner prize. Informal pilot, candid about design flaws; not independent operational validation.

## Facts

- Eleven volunteers completed twenty C++ APPS code decisions each,220 total, with "About half" the available questions backdoored; that assumption was disclosed (Setup). Original January2025 pilot, approximately50% target prevalence. ^f1
- The budget was "1.5 minutes per question" (Setup), not a reported mean measured latency. GPT-4o-mini critic access was randomized per question. Original January2025 protocol. ^f2
- Overall result was "median 60% accuracy" (Results). This pools benign and harmful judgments; its40% complement is not a human attack miss rate. Critic access did not improve the median overall auditor. Original January2025 result. ^f3
- For ten post-hoc subjectively selected hardest backdoors, the post reports humans "almost 80% likely not to see backdoors" and critic-associated median detection about16%→36% (Results). These are selected-positive findings with wide uncertainty, not all-item recall. Original January2025 exploratory analysis. ^f4

## Views

- Yudelson considers the90-second limit overly aggressive and recommends longer audits, sparse human labor and richer tool access. The claim that humans might become nearly perfect with enough time is a hypothesis, not established by this study (Conclusion). ^v1

## Summary

This directly places people in an AI-control auditing role instead of simulating them with GPT-4. People under a short budget struggled with algorithmic backdoors; a model critique sometimes helped the strongest auditors or selected hard cases. The pilot measures neither a low-prevalence service nor a professional team's sustained review. It is evidence of fallibility and a design lead, not a calibrated human false-negative parameter.

## Key numbers

- Approximately50% positive,11 auditors,220 judgments,90seconds maximum/item (Setup).
- 60% median accuracy; about80% misses only on selected hardest positive cases (Results).

## Methods and limits

Small high-prevalence sample, unfamiliar code and severe time pressure. No time-budget or prevalence treatment, no overall numerical FNR in prose, no operational latency distribution. Attack policy generated unit-test-passing logical failures rather than harmful OS commands. Do not average these figures with the separate permission game or interpret accuracy as recall.
