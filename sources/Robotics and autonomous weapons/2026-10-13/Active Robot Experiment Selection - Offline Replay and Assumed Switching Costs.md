---
type: "source"
kind: "paper"
title: "Efficient Evaluation of Multi-Task Robot Policies With Active Experiment Selection"
author: ["Anwar, Abrar","Gupta, Rohan","Merchant, Zain","Ghosh, Sayan","Neiswanger, Willie","Thomason, Jesse"]
issued: "2025-02-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.09829"
arxiv: "2502.09829"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Efficient Evaluation of Multi-Task Robot Policies With Active Experiment Selection

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header, abstract, introduction, method and offline dataset sections. No final CoRL edition checked. Editions/copies: [arXiv edition](http://arxiv.org/abs/2502.09829); [arXiv edition](https://arxiv.org/html/2502.09829v1).

**Who is behind it.** USC robotics researchers; acknowledgments disclose partial Army Research Lab Army AI Innovations Institute support (W911NF-23-2-0010). The developers evaluate their own sampling method retrospectively.

## Facts

- 81 tasks; each policy-task pair observed once; single continuous progress value becomes Gaussian mean with fixed SD. Exact excerpt: "evaluated once each" ([V Evaluation on Offline Datasets, HAMSTER](https://arxiv.org/html/2502.09829v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Partial success 0.5 rounded down into binary success metric. Exact excerpt: "round the partial successes down" ([V Evaluation on Offline Datasets, OpenVLA](https://arxiv.org/html/2502.09829v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Anwar and coauthors argue that natural-language task similarity and cost-aware expected information gain can reduce robot evaluation effort, based on their offline experiments. No quantitative confidence level was stated in the passages examined. ^v1
- Importer assessment: validate allocation on prospective held-out hazardous conditions and measured operator costs; improved mean estimates alone do not establish rare-failure detection. This is an importer inference. ^v2

## Summary

The paper treats evaluation of multiple robot policies on multiple tasks as estimating a matrix of performance distributions. A learned surrogate uses task and policy representations to predict outcomes for combinations that have received few trials. Language descriptions provide a prior over task similarity, and an expected-information-gain heuristic chooses the next experiment while penalizing task changes. Experiments replay existing real-robot evaluation data and simulated MetaWorld rollouts. This distinction matters because repeated HAMSTER outcomes are sampled from distributions constructed around single observed task-progress values, while OpenVLA partial successes are reduced to binary outcomes. The claimed savings therefore depend on both the sampling method and assumptions about outcome variability and switching effort. The result supports testing more efficient evaluation allocation, but does not establish improved identification of rare hazardous failures or calibrated safety assurance. The mechanism transfers information between related tasks: observations from one combination update a model that estimates other combinations, making some trials more informative than others. Binary outcomes use Bernoulli models, while continuous outcomes use Gaussian mixtures. Task similarity can reduce redundant testing, but this also makes the learned relationship between tasks consequential for omitted experiments. The authors acknowledge naive fixed execution costs, which miss outcome-dependent work such as cleaning up a failure. Prospective validation should therefore examine both estimation errors and actual operator effort under realistic resets and heterogeneous failures.

## Key numbers

- 81 tasks; each policy-task pair observed once; single continuous progress value becomes Gaussian mean with fixed SD. (V Evaluation on Offline Datasets, HAMSTER; see Facts.)
- Partial success 0.5 rounded down into binary success metric. (V Evaluation on Offline Datasets, OpenVLA; see Facts.)

## Methods and limits

Offline sampling from HAMSTER, OpenVLA and MetaWorld; MLP surrogate with task embeddings, test-time dropout and cost-aware information gain. Real trial costs simplified; HAMSTER Gaussian variability constructed from one observation; OpenVLA partial successes rounded down. Read v1, not final conference edition.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header, abstract, introduction, method and offline dataset sections. No final CoRL edition checked. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
