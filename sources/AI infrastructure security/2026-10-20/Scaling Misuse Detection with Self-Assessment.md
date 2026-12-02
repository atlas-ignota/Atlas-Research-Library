---
type: "source"
kind: "post"
title: "Scaling Misuse Detection with Self-Assessment"
author: ["Zhang, Yiming","Xia, Chen","Dau, Andy","Wang, John","Yu, James","Chen, Bobby","Terzis, Andreas","Carlini, Nicholas","Jones, Erik"]
issued: "2026-10-16"
publisher: "Anthropic Safeguards Blog"
link: "https://safeguards.anthropic.com/2026/self-assessment/"
original: "https://safeguards.anthropic.com/2026/self-assessment/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scaling Misuse Detection with Self-Assessment

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Scaling Misuse Detection with Self-Assessment.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://safeguards.anthropic.com/2026/self-assessment/); this is a source reading, without experimental replication.

## Who is behind it

Anthropic safeguard developers report their own production system and enforcement. Commercial/operator interests, undisclosed sample size and shared teacher labels mean this is not independent harm adjudication.

## Facts

- At 1% FPR against its teacher classifier, Fable 5 self-assessment recalls 78% of teacher flags and 94% of high-priority flags; sample size is undisclosed. Exact excerpt: "recalls 78%" (Results, Self-assessment in Claude Fable 5). As of 2026-10-16. original operator evaluation ^f1
- Production self-assessment flags conversations for offline review rather than blocking them in real time. Exact excerpt: "it does not block them" (Results, Can self-assessment block attacks?). As of 2026-10-16. original operator deployment description ^f2

## Views

- Anthropic presents self-assessment as an efficient wide-coverage first stage for investigation, explicitly stating it is not robust enough to stop a dedicated adaptive attacker or reliably monitor the model's own conduct. ^v1

## Summary

Anthropic trains Claude to append compact safety assessments to its conversations, reusing cached computation and distilling a policy-prompted teacher. On sampled production traffic, Fable 5 recalls 78% of teacher-flagged conversations and 94% of high-priority ones at 1% FPR (Results), with no sample size disclosed. Production use is passive, running since June and excluding zero-data-retention traffic (Discussion; footnote 8). A separate 24-task cybersecurity blocking experiment, with production classifiers disabled, reduces successful attacks from 19 to 13; the prompted classifier reduces them to six (Results). A September romance-scam investigation reportedly led to human review and account bans. Teacher blind spots, shared agent/monitor errors and adaptive evasion limit interpretation.

## Methods and limits

Main methods/results/discussion/data handling/limitations and footnotes; no figure-image inspection, telemetry, linked incident records or replication.

Operator self-report; same teacher trains and labels evaluation; flags are review signals rather than confirmed harm; no production blocking; excluded zero-retention traffic; adaptive resistance weak; model conduct monitoring unproven.

## Import checks and corrections

- Date/byline verified on header. Keep recall conditional on teacher labels and cyber experiment's classifiers-disabled setting.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://safeguards.anthropic.com/2026/self-assessment/
