---
type: "source"
kind: "paper"
title: "SAEScientist-Bench: Can AI Agents Conduct Autonomous SAE Interpretability Research?"
author: ["Tan, Yuqiao","He, Shizhu","Zhao, Jun","Liu, Kang"]
issued: "2026-09-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.09113"
arxiv: "2609.09113"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SAEScientist-Bench: Can AI Agents Conduct Autonomous SAE Interpretability Research?

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Chinese Academy of Sciences Institute of Automation and University of Chinese Academy of Sciences. Benchmark creators evaluate their framework.

## Facts

- Ten configurations perform twenty concept-layer tasks with three independent investigations each , selecting single Gemma-2-9B-IT SAE features. Source text: "three independent" (§4.2). source edition 2026-09-08; original documented statement; checked 2026-10-15. ^c2i-20261015-067-f1
- Best agent steering scores 31.47 versus curated reference 57.75; best selectivity 92.91 versus 98.92 . These are different agents and metrics. Source text: "Steering" (Introduction summary and Table 1; steering/selectivity outcomes differ). source edition 2026-09-08; original documented statement; checked 2026-10-15. ^c2i-20261015-067-f2

## Views

Authors see causal steering as a bottleneck beyond activation discrimination. Useful measurable task, not a demonstration of autonomous safety research or matched human productivity. ^c2i-20261015-067-v1

## Summary

Expert is a curated feature reference, not time-matched researchers. Test reuse and different scale-selection procedures complicate expert-gap interpretation. Harnesses differ; failures are retried and a sixty-minute timeout applies (A.3).

Steering rewards target induction without subtracting instruction failures; rank spans 0–200 while other components span 0–100. Composite weighting is therefore consequential. GPT-4o judging needs independent validation: Table26 gives full preservation to six- and eleven-line outputs for a four-line request.

§5.4 appears to group Sol/Opus4.8 with Portuguese expert-feature recovery; Tables6/16 identify different features. Treat this as textual inconsistency, not exact recovery.

## Key numbers

- Ten configurations perform twenty concept-layer tasks with three independent investigations each , selecting single Gemma-2-9B-IT SAE features. (§4.2).
- Best agent steering scores 31.47 versus curated reference 57.75; best selectivity 92.91 versus 98.92 . These are different agents and metrics. (Introduction summary and Table 1; steering/selectivity outcomes differ).

## Methods and limits

Dot reading record: Read v1 main/A and selected C/D/E; checked v2 claims/methods. Remaining traces/figures/code uninspected. CAS/UCAS benchmark-developer preprint; favorable autonomous-research framing.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read v1 main/A and selected C/D/E; checked v2 claims/methods. Remaining traces/figures/code uninspected. CAS/UCAS benchmark-developer preprint; favorable autonomous-research framing.

## Versions and access

- https://arxiv.org/html/2609.09113v2
