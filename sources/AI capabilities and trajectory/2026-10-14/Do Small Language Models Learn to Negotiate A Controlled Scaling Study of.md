---
type: source
kind: paper
title: "Do Small Language Models Learn to Negotiate? A Controlled Scaling Study of RL-Trained Sellers"
author: ["Tabacof, Pedro","Joglekar, Sagar"]
issued: 2026-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.06204"
arxiv: "2610.06204"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Cooperation mechanisms among AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Do Small Language Models Learn to Negotiate? A Controlled Scaling Study of RL-Trained Sellers

## Provenance

Imported from the dot draft `Small Negotiation Models - Tuning and Opponent Coverage Confound Scaling Claims.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read main paper and selected protocol-deviation appendix; code, remaining appendices and training logs not audited. Fin AI Research/Intercom authors; workshop-marked arXiv manuscript, no third-party funding or competing interests declared. Commercial interest in efficient agents, with unusually explicit limitations.

## Facts

- Section 4 identifies "64 seed clusters" not 1,152 independent evaluation observations per arm; intervals exclude training-run variability. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Section 3 reports "one training run" per size/rate arm; architecture and training FLOPs also vary with size. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Tabacof: Tabacof and coauthors recommend tuning learning rates and evaluating multiple opponent families. Shared-rate gains increase in point estimates with size; no scaling law is identified. Higher-rate and frontier-seller comparisons are exploratory, not equivalence tests. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered main paper and selected protocol-deviation appendix; code, remaining appendices and training logs not audited. Fin AI Research/Intercom authors; workshop-marked arXiv manuscript, no third-party funding or competing interests declared. Commercial interest in efficient agents, with unusually explicit limitations.

Section 4 identifies 64 seed clusters not 1,152 independent evaluation observations per arm; intervals exclude training-run variability.

Section 3 reports one training run per size/rate arm; architecture and training FLOPs also vary with size.

Authors recommend tuning learning rates and evaluating multiple opponent families. Shared-rate gains increase in point estimates with size; no scaling law is identified. Higher-rate and frontier-seller comparisons are exploratory, not equivalence tests.

programmed utility remains a proxy; seller gains can redistribute buyer surplus rather than improve welfare. Held-out car-domain ordering does not reproduce the pooled ordering; a planned sample extension was omitted for cost. No human bargaining, outside option, compute-matched size comparison, or measured serving-cost advantage establishes deployment value.

Separate performance of a configured model and workflow from general research or agent capability. The relevant follow-up is a prospective comparison with matched tasks, costs, and independent outcome checks, including the conditions excluded by the reported evaluation.

## Key numbers

- Section 4 identifies "64 seed clusters" not 1,152 independent evaluation observations per arm; intervals exclude training-run variability. (Facts ^f1)

- Section 3 reports "one training run" per size/rate arm; architecture and training FLOPs also vary with size. (Facts ^f2)

## Methods and limits

Analyst: programmed utility remains a proxy; seller gains can redistribute buyer surplus rather than improve welfare. Held-out car-domain ordering does not reproduce the pooled ordering; a planned sample extension was omitted for cost. No human bargaining, outside option, compute-matched size comparison, or measured serving-cost advantage establishes deployment value.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2610.06204v1). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

