---
type: "source"
kind: "paper"
title: "Weighted Ensemble Sampling for Rare-Event Estimation in Language Models"
author: ["Liu, Zixuan","Didier, Gustavo","Wu, Fangzheng","Summa, Brian","Zheng, Zizhan"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.19202"
arxiv: "2610.19202"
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

# Weighted Ensemble Sampling for Rare-Event Estimation in Language Models

**Provenance.** Imported from dot escher 2026-11-04/Weighted Ensemble Sampling - Conditional Risk and Variance Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.19202v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "conditioned on a fixed prompt" (§2.1ProblemSetup). This is a rare event under a particular model, prompt and evaluator, not an incidence estimate over deployment inputs. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "is exactly unbiased" (§2.3Proposition1/AppendixC.1). The construction uses original-model propagation and weighted resampling that retains occupied bins and probability mass; unbiasedness does not guarantee low variance. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: No real-world assurance or intervention outcome is established by the inspected analysis. ^v1

## Summary

Weighted ensemble sampling estimates evaluator-defined rare events in model completions for a fixed prompt. It propagates samples under the original model, bins partial trajectories and reallocates weighted samples to promising regions while preserving probability mass. The theoretical estimator is unbiased under this construction, but unbiasedness does not establish low finite-sample variance or validate the event evaluator. Coordinate choice can materially affect efficiency; hybrid coordinates can use internal representations. The method addresses conditional completion risk rather than deployment incidence across changing inputs and behaviors. No real-world assurance or intervention outcome is established by the inspected analysis.

## Methods and limits

Selected original passages checked; no artifact audit, deployment validation or replication.
