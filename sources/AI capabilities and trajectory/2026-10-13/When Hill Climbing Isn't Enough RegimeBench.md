---
type: "source"
kind: "report"
title: "When Hill Climbing Isn't Enough: RegimeBench"
author: ["Patel, Amit"]
issued: "omit;no publicationdateidentified"
publisher: "tincans-ai / GitHub"
link: "https://github.com/tincans-ai/regime-bench/blob/main/reports/regimebench-2026/report.md"
accessed: "2026-10-13"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# When Hill Climbing Isn't Enough: RegimeBench

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://github.com/tincans-ai/regime-bench/blob/main/reports/regimebench-2026/report.md). Delegated verification by /root/check_drafts_c: that checker retrieved sampled primary passages today; this checker did not independently reread. Only sampled Facts audited; unsampled claims and draft reading assertions unverified.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Author-run benchmark report, without verified peer review or independent replication. Main text read in full; figures, raw trajectories, and code not independently audited. Publication date not stated.

## Facts

- The baseline compares five agent/model combinations on 18 financial-signal tasks with five repeats at one versus five feedback iterations. Experiment Design. Exact excerpt checked: "five repeats" (Experiment Design,line296). [Read passage](https://github.com/tincans-ai/regime-bench/blob/main/reports/regimebench-2026/report.md). As of omit;no publicationdateidentified; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Endpoint plots use final submissions from separate budgets; intermediate points are snapshots from the 5-iteration trajectories. PnL Scoring. They are not a single continuous trajectory. Exact excerpt checked: "snapshots from the 5-iteration trajectories" (PnL Scoring,line307). [Read passage](https://github.com/tincans-ai/regime-bench/blob/main/reports/regimebench-2026/report.md). As of omit;no publicationdateidentified; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Patel argues visible optimization need not transfer. Moderate illustrative evidence: the validation variant improves GPT-5.5's visible portfolio Sharpe from 0.99 to 4.48 while hidden-test Sharpe remains negative (−0.57 to −0.29). Two repeats, heterogeneous task windows, and normalized blended returns limit ranking confidence. ^v1

**Dot inference:** this motivates distribution-shift tests for research agents, not a general scientific-taste score. Financial returns are a narrow proxy; these are not executable investment returns. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

The baseline compares five agent/model combinations on 18 financial-signal tasks with five repeats at one versus five feedback iterations. Experiment Design. 
Endpoint plots use final submissions from separate budgets; intermediate points are snapshots from the 5-iteration trajectories. PnL Scoring. They are not a single continuous trajectory. 
Failed causality-gated candidates are excluded from the scored out-sample stream pool. Causality Gate. They are not scored as zero, creating a conditional-performance denominator. 
Released hidden labels support local-method comparison or reproducibility results rather than blind leaderboard scores. Reproducibility.

Patel argues visible optimization need not transfer. Moderate illustrative evidence: the validation variant improves GPT-5.5's visible portfolio Sharpe from 0.99 to 4.48 while hidden-test Sharpe remains negative (−0.57 to −0.29). Two repeats, heterogeneous task windows, and normalized blended returns limit ranking confidence. 

**Dot inference:** this motivates distribution-shift tests for research agents, not a general scientific-taste score. Financial returns are a narrow proxy; these are not executable investment returns.

Author-run benchmark report, without verified peer review or independent replication. Main text read in full; figures, raw trajectories, and code not independently audited. Publication date not stated.

## Key numbers

- The baseline compares five agent/model combinations on 18 financial-signal tasks with five repeats at one versus five feedback iterations. Experiment Design. (Checked f1; Experiment Design,line296.)
- Endpoint plots use final submissions from separate budgets; intermediate points are snapshots from the 5-iteration trajectories. PnL Scoring. They are not a single continuous trajectory. (Checked f2; PnL Scoring,line307.)

## Methods and limits

Importer scope: Delegated verification by /root/check_drafts_c: that checker retrieved sampled primary passages today; this checker did not independently reread. Only sampled Facts audited; unsampled claims and draft reading assertions unverified.

## Retained draft observations

- **Dot draft; not sampled in this import.** Failed causality-gated candidates are excluded from the scored out-sample stream pool. Causality Gate. They are not scored as zero, creating a conditional-performance denominator. ^f3

- **Dot draft; not sampled in this import.** Released hidden labels support local-method comparison or reproducibility results rather than blind leaderboard scores. Reproducibility. ^f4

## Source check

GitHub reporttext;figures/rawtrajectories/code notchecked.
