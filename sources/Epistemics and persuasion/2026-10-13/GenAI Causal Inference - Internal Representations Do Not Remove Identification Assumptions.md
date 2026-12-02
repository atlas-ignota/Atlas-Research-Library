---
type: "source"
kind: "paper"
title: "Causal Inference with Generative Artificial Intelligence: Application to Texts as Treatments"
author: ["Imai, Kosuke","Nakamura, Kentaro"]
issued: "2026-07-27"
publisher: "Journal of the American Statistical Association"
link: "http://dx.doi.org/10.1080/01621459.2026.2689629"
doi: "10.1080/01621459.2026.2689629"
arxiv: "2410.00903"
accessed: "2026-10-13"
license: "https://doi.org/10.1080/policies-text-data-mining"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Causal inference for unstructured content"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Causal Inference with Generative Artificial Intelligence: Application to Texts as Treatments

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read author-hosted journal PDF introduction, assumptions/identification and simulation-results paragraph; empirical Table 1 and proofs not independently audited. Editions/copies: [DOI](http://dx.doi.org/10.1080/01621459.2026.2689629); [read copy](https://imai.fas.harvard.edu/research/files/LLM.pdf).

**Who is behind it.** Imai and Nakamura authored the JASA article; author-hosted journal PDF. Institutional affiliations/funding not independently checked.

## Facts

- Feature intervention must be possible with confounders fixed; assumptions imply support/overlap. Exact excerpt: "Separability of Treatment and Confounding Features" ([section 3.1, printed pp.4-5, Assumption 5](https://imai.fas.harvard.edu/research/files/LLM.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Statement refers to the simulation condition violating separability, not a universal real-world comparison. Exact excerpt: "all estimators, including ours, perform poorly" ([section 4.3, printed p.10](https://imai.fas.harvard.edu/research/files/LLM.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Imai and Nakamura propose internal representations as a way to learn relevant confounding features while retaining overlap. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: their own separability-failure simulations show that representation-based estimation does not eliminate identification assumptions. This is an importer inference. ^v2

## Summary

Imai and Nakamura propose using a generative model's internal representations to estimate the effect of a feature embedded in text. Randomly assigning a whole biography is different from isolating one characteristic of that biography, so the identification argument requires a separation between treatment and confounding features. In the candidate-profile example, it must be possible to consider texts with and without a military background while holding the relevant confounders fixed. The formal conditions imply overlap for those features and guide learning a representation suitable for adjustment. In the simulations reviewed, when separability holds, the proposed estimator performs well relative to selected alternatives. When it fails, the authors report poor performance for every compared estimator, including their own. This makes the assumptions part of the substantive research design, rather than a technical detail that representation learning removes. Empirical reanalysis and proofs were not independently audited here.

The method distinguishes the high-dimensional internal representation from the lower-dimensional deconfounder used for adjustment. Conditioning directly on a representation that determines the treatment can undermine overlap, so learning relevant confounding information is more specific than using all model features. The paper's identification conditions determine what constitutes the feature-level effect. In the simulations, violations produce increasing bias and poor interval coverage as confounding strengthens. The inferential target is the effect of a separable treatment feature, rather than a generic ability to extract causality from arbitrary generated text.

## Key numbers

- No quantitative outcome estimate is established by the two checked fact passages.

## Methods and limits

Generative-model representations, learned deconfounder and causal estimation; simulation comparisons vary confounding and separability. Empirical reanalysis not audited.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read author-hosted journal PDF introduction, assumptions/identification and simulation-results paragraph; empirical Table 1 and proofs not independently audited. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- The bibliography helper identifies arXiv:2410.00903 as an open submitted edition of this journal work; no separate note was created for it.
