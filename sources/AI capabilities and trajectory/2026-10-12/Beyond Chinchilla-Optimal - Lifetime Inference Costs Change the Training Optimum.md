---
type: source
kind: paper
title: "Beyond Chinchilla-Optimal: Accounting for Inference in Language Model Scaling Laws"
author: ["Sardana, Nikhil", "Portes, Jacob", "Doubov, Sasha", "Frankle, Jonathan"]
issued: 2023-12-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2401.00448"
accessed: "2026-10-12"
tier: 2
arxiv: "2401.00448"
revised: 2025-04-14
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale","AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Beyond Chinchilla-Optimal - Lifetime Inference Costs Change the Training Optimum.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# Beyond Chinchilla-Optimal: Accounting for Inference in Language Model Scaling Laws

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata, abstract, introduction and real-world-cost model limitation.

**Who is behind it.** All authors affiliated with Databricks MosaicML; vendor research on training/deployment efficiency.

## Facts

- The empirical validation trained47models. "we train 47 models" (Abstract). As of 2025-04-14. This source is original for its reported study, framework, test, or program description. [Source](https://arxiv.org/html/2401.00448v3). ^f1
- The cost model omits latency requirements. "we leave aside latency requirements" (Section6,Eq.6 discussion). As of 2025-04-14. This source is original for its reported study, framework, test, or program description. [Source](https://arxiv.org/html/2401.00448v3). ^f2

## Views

- Authors argue sufficient lifetime demand favors smaller models trained longer at matched pretraining quality. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2401.00448v3). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The paper extends language-model scaling economics from training compute to expected lifetime inference demand. The checked model holds a quality proxy fixed while varying model size and training data. A smaller model may cost more to train to that target yet recover the extra expenditure through cheaper repeated inference. Training-only optimality and lifetime cost optimality can therefore recommend different designs.

The supplied draft additionally reports experiments with 47 models spanning 150 million to six billion parameters and unusually high token-to-parameter ratios. It distinguishes the longest small-model experiment from the ratios reached by larger models. It also notes that fits learned at typical ratios overestimate gains from additional tokens in extreme regimes. Continued improvement within the tested range should not be interpreted as evidence of unlimited scaling through data.

Cost conclusions depend on anticipated demand, the relationship between loss and useful quality, data availability and operational hardware assumptions. The checked dollar-cost discussion leaves latency aside and assumes size-independent utilization and cost per operation. Its savings are conditional calculations rather than audited deployment bills or current API-price measurements. Databricks/MosaicML affiliation gives the authors relevant experience and a commercial interest in efficient training.

## Key numbers

- 47 models,150M–6Bparameters, up to 10000 tokens/parameter (Introduction).

## Methods and limits

- Empirical training runs plus conditional FLOP/dollar optimization.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.
- Record revision2025-04-14 separately from initial issue2023-12-31. Dollar savings are modeled, not measured bills.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.
