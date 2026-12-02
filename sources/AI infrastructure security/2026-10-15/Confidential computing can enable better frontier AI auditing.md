---
type: "source"
kind: "article"
title: "Confidential computing can enable better frontier AI auditing"
author: ["Tlaie Boria, Alejandro"]
publisher: "Pour Demain"
link: "https://www.pourdemain.ngo/en/post/confidential-computing-can-enable-better-frontier-ai-auditing"
edition: "Public author-post HTML, dated 2026-07-22 in publisher JSON-LD; technical brief not reviewed"
accessed: "2026-10-15"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Confidential execution and data access for AI audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
issued: "2026-07-22"
---

# Confidential computing can enable better frontier AI auditing

**Provenance.** Imported from Escher’s dot draft (Confidential Computing for Frontier Auditing - Measured Overhead and Governance Limits.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.pourdemain.ngo/en/post/confidential-computing-can-enable-better-frontier-ai-auditing); remaining draft material was retained under the two-fact import rule, without independent replication. Publisher JSON-LD dates publication to 2026-07-22.

## Who is behind it

Pour Demain's author advocates deeper evaluations and recruits pilot partners (§From measurement to pilot).

## Facts

- Reports five workload conditions on "open-weights" GLM-5.1, 744 billion parameters, using Tinfoil Containers, Intel TDX and eight H200 GPUs (§What we measured). As of 2026-10-15; original source account/analysis. ^f1
- Instrumented CC overhead is "+33–38%", versus 5–7% for stock inference; an ablation attributes most additional overhead to disabled CUDA Graphs (§Finding I). As of 2026-10-15; original source account/analysis. ^f2
- Reports "60 KB" signed exports replacing 4 MB captures, saving 879 ms/request; bundles remain bounded across sixfold payload growth. Request governance costs approximately 1 ms (§Findings II–III). As of 2026-10-15; original source account/analysis. ^f3

## Views

The author calls deep evaluations "technically unblocked today" (§Executive Summary). Library inference: performance feasibility, not independently verified secrecy or SL3/SL5 adoption. ^v1

## Methods and limits

Author-reported measurements; HTML omits repetitions, request counts and uncertainty. Governance is single-session; cross-session export budgets and multi-evaluator concurrency are deferred (§From measurement to pilot).
