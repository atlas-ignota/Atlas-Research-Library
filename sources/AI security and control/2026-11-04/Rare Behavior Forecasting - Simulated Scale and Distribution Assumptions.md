---
type: "source"
kind: "paper"
title: "Forecasting Rare Language Model Behaviors"
author: ["Jones, Erik","Tong, Meg","Mu, Jesse","Mahfoud, Mohammed","Leike, Jan","Grosse, Roger","Kaplan, Jared","Fithian, William","Perez, Ethan","Sharma, Mrinank"]
issued: "2025-02-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.16797"
arxiv: "2502.16797"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Forecasting Rare Language Model Behaviors

**Provenance.** Imported from dot escher 2026-11-04/Rare Behavior Forecasting - Simulated Scale and Distribution Assumptions.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2502.16797v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "as many non-overlapping" (§4.2 worst-query risk validation). Generated queries split into evaluation/deployment sets of sizesm+n; independent simulated scale-up, not real observed deployment incidence. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "We do not study distribution shifts between evaluation and deployment queries" (§7 Limitations). Only number-of-query shifts studied; adaptive adversary/new usage settings acknowledged. §4.2 prose reports within-order-of-magnitude forecasts72% specifically worst-query risk. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Results therefore concern a defined scale-up problem and should not be transferred directly to arbitrary future deployment safety. ^v1

## Summary

The preprint forecasts rare model behavior when a smaller evaluation query sample is scaled to a larger pool from the same distribution. Its validation partitions generated queries into nonoverlapping evaluation and deployment sets, so deployment is simulated rather than a longitudinal record of actual users. The worst-query experiment reports that Gumbel-tail forecasts fall within an order of magnitude of the observed maximum risk in seventy-two percent of cases. The authors explicitly leave evaluation-to-deployment distribution shifts unstudied, including adaptive adversaries and new use settings. Results therefore concern a defined scale-up problem and should not be transferred directly to arbitrary future deployment safety.

## Methods and limits

Read validation and limitations passages, no code/replication or graph inspection. 72% reported in source prose but separate from primary selected checks.
