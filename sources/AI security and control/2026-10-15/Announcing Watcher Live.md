---
type: "source"
kind: "post"
title: "Announcing Watcher Live"
author: ["Jotautaité, Monika","Gillioz, Victor","Hobbhahn, Marius"]
issued: "2026-09"
publisher: "Apollo Research PBC"
link: "https://watcher.apolloresearch.ai/blog/announcing-watcher-live/"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Monitoring and intervention for internal AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Announcing Watcher Live

## Provenance

Imported from `dot escher 2026-10-15/Watcher Live - Action Recall and Cessation Evidence Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Apollo's monitoring researchers evaluate their commercial product; relevant expertise, vendor incentives, no independent validation reported.

## Facts

- Rules→triage→gateway approve, block or escalate individual actions (“for that action”; How it works). As of 2026-09; original source statement. ^c2imp20261015-61-f1

- Fidelity uses 1,965 synthetic calls seeded from 900 sessions; default thresholds 6/6 report 92.9% recall at severity 8–10 and zero observed benign 1–3 flags (“does not block any”; Performance, Figure 1 discussion). As of 2026-09; original source statement. ^c2imp20261015-61-f2

## Views

Authors present calibrated defaults. Library inference: action discrimination does not establish whole-agent cessation or production harm reduction. ^c2imp20261015-61-v1

## Summary

Watcher Live makes decisions about individual proposed actions using a staged monitoring pipeline. Its reported recall and benign-call results come from the specified evaluation data and severity definitions. They do not measure how quickly all relevant activity ceases after a shutdown request. The operational questions include coverage of the action stream, threshold choices, escalation behavior and cost or latency overhead in the actual harness.

## Key numbers

- Fidelity uses 1,965 synthetic calls seeded from 900 sessions; default thresholds 6/6 report 92.9% recall at severity 8–10 and zero observed benign 1–3 flags (“does not block any”; Performance, Figure 1 discussion). As of 2026-09; original source statement.

## Methods and limits

Severity judges control loss, not measured damage. A research scientist labels >100 steps; frontier-model judgments scale labels; blinded meta-judging is suggested for disagreements. Configuration selection uses these evaluations. No reported agreement statistic, disjoint test split, per-severity denominators, uncertainty or cessation/production-harm test. Zero observed benign flags does not establish a population false-positive bound.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://watcher.apolloresearch.ai/blog/announcing-watcher-live/
