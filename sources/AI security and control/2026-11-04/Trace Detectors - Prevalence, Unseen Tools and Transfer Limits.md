---
type: "source"
kind: "paper"
title: "What Standard Evaluations Hide About Detectors of Hijacked LLM Agents: Rare Attacks, Unseen Tools and Benchmark Transfer"
author: ["Abbasi, Mahmoud","V., Juan M. Núñez","Shahraki, Amin"]
issued: "2026-10-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.41803"
doi: "10.48550/arXiv.2610.41803"
arxiv: "2610.41803"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Agent monitor attack construction and detection timing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# What Standard Evaluations Hide About Detectors of Hijacked LLM Agents: Rare Attacks, Unseen Tools and Benchmark Transfer

**Provenance.** Imported from dot escher 2026-11-04/Trace Detectors - Prevalence, Unseen Tools and Transfer Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.41803v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Our setting is therefore a post hoc audit" (§III-A threat/evaluation setting). Scores finished sessions once; recall identifies already-hijacked sessions, not prevented actions. Prevalence1–10% hypothetical audited share, not deployment measure. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "It is not LlamaFirewall as deployed" (§III-C Released action monitor). No PromptGuard, posthoc scan, nondefault backbones; results bound selected released prompt/evaluation, not complete deployed product. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Selected detector results should not become claims of live containment or product-wide performance. ^v1

## Summary

The paper studies how trace-detector performance depends on assumed attack prevalence, tool coverage and benchmark transfer. The evaluations score recorded completed sessions, so an alert identifies an already completed hijack rather than proving harm prevention. The source also makes a product boundary explicit: its use of the released AlignmentCheck prompt omits PromptGuard, changes backbones and runs after the fact, so it is not LlamaFirewall as deployed. The abstract’s precision and transfer findings are useful evaluation warnings, but their prevalence weighting is hypothetical and no adaptive attacker is tested. Selected detector results should not become claims of live containment or product-wide performance.

## Methods and limits

Read abstract, evaluation setting, monitor configuration and external-validity text; no code/data/figures/replication. Numeric tables not visually checked.
