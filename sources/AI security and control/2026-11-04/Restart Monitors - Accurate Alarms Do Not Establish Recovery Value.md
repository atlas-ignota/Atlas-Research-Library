---
type: "source"
kind: "paper"
title: "Monitor Accuracy Isn't the Answer: A Decision-Value Framework for Evaluating AI Agent Restart Monitors"
author: ["Jain, Siddharth","Vedam, Venkat N."]
issued: "2026-10-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.36544"
doi: "10.48550/arXiv.2610.36544"
arxiv: "2610.36544"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Monitor Accuracy Isn't the Answer: A Decision-Value Framework for Evaluating AI Agent Restart Monitors

**Provenance.** Imported from dot escher 2026-11-04/Restart Monitors - Accurate Alarms Do Not Establish Recovery Value.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.36544v1).

**Who is behind it.** Intuit-affiliated authors; author-run preprint.

## Facts

- The source states "These are analytical controls, not measured monitor performance." (§4.1). The analytical example holds alarm accuracy at 90% while restart gain varies under independent clean restart and zero overhead assumptions. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "all 103 comparisons with live data remain unresolved by the simultaneous certificate." (Introduction/§6.3). The retrospective audit uses 130 of 194 executions on 19 selected SymPy issues; abstention does not prove continuation superior. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Costs, residual budgets, independence assumptions and actual recovery behavior must be evaluated together. ^v1

## Summary

The paper evaluates restart decisions through expected intervention value rather than classification accuracy alone. Analytical controls show that an accurate alarm can still trigger harmful restarts when little useful recovery opportunity remains. A retrospective audit of 130 traces from 194 executions on 19 selected SymPy issues compares continuation and specified restart actions under explicit sampling assumptions. None of 103 live-data comparisons meets its simultaneous sign-certification bar. That finding represents insufficient support for a particular decision rule, not proof that continuation always wins or that every statistical method must abstain. Costs, residual budgets, independence assumptions and actual recovery behavior must be evaluated together.

## Methods and limits

Selected primary text checked; no independent replication or operational validation.
