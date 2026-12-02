---
type: "source"
kind: "paper"
title: "Learning to Be Monitored: Causal Bounds and Intervention-Aware Post-Training Recipes for Chain-of-Thought Monitorability"
author: ["Fu, Qiang","Li, Xinyue","Wibisono, Andre","Cohan, Arman"]
issued: "2026-10-22"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.31733"
doi: "10.48550/arXiv.2610.31733"
arxiv: "2610.31733"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Chain-of-thought monitorability and training effects"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Learning to Be Monitored: Causal Bounds and Intervention-Aware Post-Training Recipes for Chain-of-Thought Monitorability

**Provenance.** Imported from dot escher 2026-11-04/Learning to Be Monitored - Composite Gains Do Not Identify Causal Recall.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.31733v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "upper bounds causal recall but does not generally identify it" (3, equation4 discussion). Upper endpoint minimal-criterion sensitivity can retain nonzero-width interval even unlimited data. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "increases in 26 of 27" (5.2 results aggregation). After task/seed aggregation, upper composite increases all27 configurations, lower26/27. Composites include specificity, not direct causal recall. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The reported endpoint estimates also lack confidence bounds and depend on valid retained outputs, making the relationship to unfiltered generation an additional assumption rather than a demonstrated property. ^v1

## Summary

This paper distinguishes causal monitor recall from an operational sensitivity measure and derives upper and lower bounds under stated intervention assumptions. The upper bound need not identify the actual causal quantity even with unlimited data. Its empirical post-training comparison combines recall-bound endpoints with intervention-arm specificity, then aggregates over tasks and seeds. The reported upper composite improves in all twenty-seven method/model/monitor configurations and the lower composite in twenty-six. Those improvements cannot by themselves establish improved causal recall or faithful reasoning. The reported endpoint estimates also lack confidence bounds and depend on valid retained outputs, making the relationship to unfiltered generation an additional assumption rather than a demonstrated property.

## Methods and limits

AppendixB5 endpoint plug-in estimates have no confidence bounds and use valid retained outputs; unfiltered interpretation requires selection justification. No proof/code replication.
