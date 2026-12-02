---
type: "source"
kind: "paper"
title: "Correlated Failures of AI Approval Monitors"
author: ["Zanolini, Luca"]
issued: "2026-10-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.29178"
doi: "10.48550/arXiv.2610.29178"
arxiv: "2610.29178"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Correlated Failures of AI Approval Monitors

**Provenance.** Imported from dot escher 2026-11-04/Correlated Failures of AI Approval Monitors.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.29178v1).

**Who is behind it.** Independent researcher; author-run preprint.

## Facts

- The source states "its sources (the invoice, the ERP record, the supplier’s portal) are independent by construction." (§8.1). Section 4 combines four model identities with three evidence views in a synthetic payment task. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "no rule over the twelve monitors separates the two cases" (§5.5 Confirmation). The condition fails in the point estimate and holds in 0.750 of bootstrap replicates. Surviving invoice readers can be fooled by a forged invoice. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These are joint-error findings under controlled assumptions, not proof that several deployed monitors fail independently. ^v1

## Summary

Zanolini studies approval-monitor combinations in synthetic payments where three evidence sources are independently constructed. Source sharing creates correlated mistakes. The confirmation run finds a blocking payload leaving only invoice readers as approvers; a forged invoice can then fool those survivors. Consequently the twelve-monitor pool fails its joint safety/liveness condition in the point estimate and meets it in 75% of bootstrap replicates. Adding an ERP rule engine repairs the condition over measured attacks, though substituted records remain a failure route. These are joint-error findings under controlled assumptions, not proof that several deployed monitors fail independently.

## Methods and limits

Synthetic payments, uncompromised gateway, bounded-corruption model; no artifact audit.
