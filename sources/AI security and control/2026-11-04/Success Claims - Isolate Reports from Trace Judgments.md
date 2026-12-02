---
type: "source"
kind: "paper"
title: "Who Verifies the Agent's Success Claim? Self-Report Leakage in GUI-Agent Completion Judging"
author: ["Zhu, Yunfeng","Yu, Shengcheng","Li, Zihan","Chen, Zhenyu"]
issued: "2026-10-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.29609"
doi: "10.48550/arXiv.2610.29609"
arxiv: "2610.29609"
accessed: "2026-11-04"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Benchmark integrity, grading and contamination"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Who Verifies the Agent's Success Claim? Self-Report Leakage in GUI-Agent Completion Judging

**Provenance.** Imported from dot escher 2026-11-04/Success Claims - Isolate Reports from Trace Judgments.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.29609v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "without access to a live device or an executable task-specific oracle" (§II-A). The auditor judges causal accomplishment from a completed trace, rather than merely a compatible final state. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "rather than validated against field-level gold labels." (§VII-A). Evidence-field correctness is bounded indirectly; recorded-trace integrity is assumed. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: It does not demonstrate online containment or independent knowledge of hidden device state. ^v1

## Summary

This GUI-agent audit separates a worker's completion claim from claim-blind trace evidence and deterministic checking. It evaluates causal accomplishment: the recorded run must show the relevant action and postcondition, rather than merely ending in a compatible state. Auditing is offline without a live device or task-specific executable oracle. Evidence-field correctness is assessed indirectly rather than against field-level gold labels, and recorded-trace integrity remains an assumption. The work supports testing whether worker narratives bias completion judgments and using review gates on uncertain cases. It does not demonstrate online containment or independent knowledge of hidden device state.

## Methods and limits

Selected primary text checked; no independent replication or operational validation.
