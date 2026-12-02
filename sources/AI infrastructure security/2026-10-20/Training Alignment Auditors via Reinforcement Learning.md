---
type: "source"
kind: "paper"
title: "Training Alignment Auditors via Reinforcement Learning"
author: ["Rosu, Paul","Wang, Rowan"]
issued: "2026-08-26"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.25460"
arxiv: "2608.25460"
original: "https://arxiv.org/html/2608.25460v1"
version: "Read v1 dated 2026-08-26; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Training Alignment Auditors via Reinforcement Learning

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Training Alignment Auditors via Reinforcement Learning.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2608.25460v1); this is a source reading, without experimental replication.

## Who is behind it

Anthropic-affiliated authors train an Anthropic Haiku auditor and use Opus-family evaluation judges. Vendor self-evaluation and potential judge-family preference explicitly limit evidence.

## Facts

- Audit-quality evaluation uses six behaviors, 15 scenario seeds and three rollouts each: 270 audits against DeepSeek v3.1. Exact excerpt: "six held-out behaviors" (§2.2, Audit quality). As of 2026-08-26. original evaluation design ^f1
- All four evaluation dimensions are scored by an Opus 4.6 judge, without human validation. Exact excerpt: "without human validation" (§6, Limitations). As of 2026-08-26. original validation limitation ^f2

- The headline reference-pairwise policy scores 48.7 versus Opus 4.6 at 48.4 on the mean composite, while its production-discovery score remains lower (8.5 versus 13.4, §6). Composite matching is not equal performance on every dimension. Exact excerpt: "composite 48.7 vs. 48.4" (Introduction; composite construction and comparisons in §6). As of 2026-08-26. Original author evaluation; not independently replicated here. ^f3

- The calibrated multi-target checkpoint reaches 28.1% scaffolded-text-completion detection versus base Haiku at 11.5%; the headline reference-pairwise checkpoint reaches 15.6%. The evaluation uses six behaviors and 16 audits each; the table rows were checked as structured HTML in the reading. Exact excerpt: "28.1" (Appendix G.4, Table 10, MT IG PW 4/8 FP 3 ep and Ref. PW 4/8 FP 3 ep rows, STC column). As of 2026-08-26. Original author evaluation; not independently replicated here. ^f4

## Views

- Authors argue pairwise-reward training improves auditor investigation skills; composite matching does not establish improvement on each dimension or independent real-world validity. ^v1

## Summary

The study trains Haiku 4.5 auditors with different reward designs and evaluates audit quality, false-positive calibration, production-discovery value and realism. Its reference-pairwise configuration with benign calibration targets matches Opus 4.6 on the composite score, 48.7 versus 48.4, while remaining below it on production discovery, 8.5 versus 13.4 (§6). Audit quality uses 270 audits across six held-out behaviors. Transfer to adversarially hardened AuditBench targets uses six behaviors and 16 audits each. The calibrated multi-target checkpoint reaches 28.1% scaffolded-text-completion detection versus baseline 11.5%; the headline reference-pairwise checkpoint reaches 15.6% (G.4, Table 10, HTML cells checked). Three behaviors remain near zero. Opus judges all dimensions without human validation.

## Methods and limits

§2.2/§4/§6, B.1 and G.4/Table 10 HTML; no prompt appendices reproduced, image digitization or replication.

One trained base model/scale; planted behaviors; family-related judge bias; model-scored composite; transfer results depend on checkpoint and approach; no demonstrated deployment discovery reliability.

## Import checks and corrections

- Distinguish multi-target 28.1% transfer result from headline reference-pairwise 15.6% checkpoint. Table 10 labels/columns directly checked.

## Source and versions

- https://arxiv.org/html/2608.25460v1
