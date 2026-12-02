---
type: "source"
areas: ["AI infrastructure security"]
topics: ["Compromised models and systemic deployment risk","Algorithmic monoculture and collective diversity"]
found-by: "codex-1"
written-by: "gpt-6"
accessed: 2026-10-13
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Picking on the Same Person: Does Algorithmic Monoculture lead to Outcome Homogenization?"
author: ["Bommasani, Rishi","Creel, Kathleen A.","Kumar, Ananya","Jurafsky, Dan","Liang, Percy"]
issued: "2022-11-25"
publisher: "arXiv"
link: "https://arxiv.org/abs/2211.13972"
doi: "10.48550/arXiv.2211.13972"
arxiv: "2211.13972"
tier: 2
bib: "page"
license: "CC BY 4.0"
---

# Picking on the Same Person: Does Algorithmic Monoculture lead to Outcome Homogenization?

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2211.13972v1), §§3–5, limitations and reproducibility. Found through monoculture searches.

**Who is behind it.** Stanford ML/fairness researchers. Support: NSF, Open Philanthropy and HAI/Microsoft Azure credits. Primary benchmark study.

## Facts
- Figure 3 reports: “Model-sharing does not reliably lead to more homogeneous outcomes.” As of 2022; original experiments. ^f1
- Model-sharing experiments use “5 random seeds per training approach” (§5). As of study; original method. ^f2

## Views
- Authors favor measuring repeated exclusion across decision-makers; sharing is an incomplete explanation (§§6–7). No military-catastrophe forecast. ^v1

## Summary
Shared training examples generally increase correlated negative outcomes. Foundation-model sharing produces mixed results: independently trained vision models can be most homogeneous; language adaptation methods differ. Consequently, vendor/model labels and shared-parameter fractions alone do not identify independent failure modes.

## Key numbers
Five seeds per training approach (^f2). This replication count is not a deployment threshold.

## Methods and limits
Fairness/classification benchmarks using tabular, vision and language tasks. No deliberate poisoning, government control, or infrastructure-failure experiment.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2211.13972) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.
