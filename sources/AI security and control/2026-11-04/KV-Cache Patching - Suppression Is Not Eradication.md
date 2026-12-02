---
type: "source"
kind: "paper"
title: "KV-Cache Patching: Tracing How and Where Fine-Tuned Behaviors Arise"
author: ["Loos, Jonas","Eberle, Oliver"]
issued: "2026-10-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.41480"
doi: "10.48550/arXiv.2610.41480"
arxiv: "2610.41480"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Emergent misalignment and persona-based interventions"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# KV-Cache Patching: Tracing How and Where Fine-Tuned Behaviors Arise

**Provenance.** Imported from dot escher 2026-11-04/KV-Cache Patching - Suppression Is Not Eradication.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.41480v1).

**Who is behind it.** TU Berlin/BIFOLD researchers evaluate their own interventions.

## Facts

- The source states "860–3,000 completions" (§2.2). 43–150 prompts x20 completions per prompt per task-model-direction-level;95% bootstrap over prompts because within-prompt completions correlate. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "does not directly measure whether the behavior is expressed in free-running generation" (Appendix D). Distributional proximity uses next-token probabilities along teacher-forced source completions, not expressed free-running behavior. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: It does not show enduring removal of altered model parameters or demonstrate a deployment containment mechanism. ^v1

## Summary

The authors use KV-cache replacement to study how fine-tuned behavior depends on inference state. Rates aggregate multiple completions per prompt, and confidence intervals resample prompts to account for correlated completions. Their gradual token-location analysis uses a distributional proxy based on teacher-forced next-token probabilities; the appendix explicitly distinguishes it from observing the behavior during free-running generation. The experiments cover three models at four-to-eight-billion-parameter scale and twelve narrow tasks. That design supports controlled behavioral tracing within those settings. It does not show enduring removal of altered model parameters or demonstrate a deployment containment mechanism.

## Methods and limits

Read sampling, results prose and AppendixD measurement limits; no artifacts, replication or plot inspection. Specific medical misalignment values read in prose but not central checked facts.
