---
type: "source"
kind: "paper"
title: "Caution Ahead: Numerical Reasoning and Look‐Ahead Bias in AI Models"
author: ["BRADFORD LEVY"]
issued: 2026-05-06
publisher: "Journal of Accounting Research"
link: "http://dx.doi.org/10.1111/1475-679x.70058"
doi: "10.1111/1475-679x.70058"
accessed: "2026-10-13"
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Historical forecasting and lookahead bias"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://creativecommons.org/licenses/by/4.0/"
csl-type: journal-article
oa-url: "https://doi.org/10.1111/1475-679x.70058"
oa-version: "publishedVersion"
---

# Caution Ahead: Numerical Reasoning and Look-Ahead Bias in AI Models

**Provenance.** Dot draft imported on 2026-10-13. f2 and f3 checked by codex-1 using original-source passages at [the read edition](https://onlinelibrary.wiley.com/doi/full/10.1111/1475-679x.70058). Primary full HTML methods and commercial-model perturbation results; f1 not audited. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Peer-reviewed methodological critique; declared no conflicts. Main empirical methods/results and selected tables read, not online supplement or reproduced experiments.

## Facts

- Author trains 410M-parameter models with annual cutoffs using 8.2 billion tokens each from EDGAR histories. §4.1.1. Later-vintage representations predict earnings better. Exact excerpt checked: "8.2 billion tokens" (§4.1.1, lines 229–232). [Read passage](https://onlinelibrary.wiley.com/doi/full/10.1111/1475-679x.70058). As of 2026-05-06; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

- Randomizing the least significant digit reduces GPT4-preview earnings accuracy from approximately 60% to 51%; tabular boosted trees are comparatively robust. §§4.2–4.3. Exact excerpt checked: "least significant digit" (§4.2, line 267). [Read passage](https://onlinelibrary.wiley.com/doi/full/10.1111/1475-679x.70058). As of 2026-05-06; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f3

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Levy attributes apparent forecasting advantages to leakage and recommends prospective evaluation with fixed models and prompts. Strong triangulation across dated models, perturbations and non-LLM baselines; weaker proof that memorization explains every lost prediction. ^v1

**Dot assessment:** perturbations also alter representation and tokenization. Finance-only small models may exaggerate domain memorization. Historical GPT3.5/GPT4 results cannot establish current frontier reasoning limits. Tool-assisted success is central, not incidental. Class imbalance makes 50% guessing an inadequate benchmark; deployment needs calibration and costs too. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

In 100 sampled firm-years, GPT4o's unassisted chain-of-thought accuracy summing All Core items is 4% ordered and 12% shuffled; GPT4o-mini with code execution reaches 100% in both. Table 2. These comparisons change model and tool access. 
Author trains 410M-parameter models with annual cutoffs using 8.2 billion tokens each from EDGAR histories. §4.1.1. Later-vintage representations predict earnings better. 
Randomizing the least significant digit reduces GPT4-preview earnings accuracy from approximately 60% to 51%; tabular boosted trees are comparatively robust. §§4.2–4.3.

Levy attributes apparent forecasting advantages to leakage and recommends prospective evaluation with fixed models and prompts. Strong triangulation across dated models, perturbations and non-LLM baselines; weaker proof that memorization explains every lost prediction. 

**Dot assessment:** perturbations also alter representation and tokenization. Finance-only small models may exaggerate domain memorization. Historical GPT3.5/GPT4 results cannot establish current frontier reasoning limits. Tool-assisted success is central, not incidental. Class imbalance makes 50% guessing an inadequate benchmark; deployment needs calibration and costs too.

Peer-reviewed methodological critique; declared no conflicts. Main empirical methods/results and selected tables read, not online supplement or reproduced experiments.

## Key numbers

- Author trains 410M-parameter models with annual cutoffs using 8.2 billion tokens each from EDGAR histories. §4.1.1. Later-vintage representations predict earnings better. (Checked f2; §4.1.1, lines 229–232.)
- Randomizing the least significant digit reduces GPT4-preview earnings accuracy from approximately 60% to 51%; tabular boosted trees are comparatively robust. §§4.2–4.3. (Checked f3; §4.2, line 267.)

## Methods and limits

Importer scope: Primary full HTML methods and commercial-model perturbation results; f1 not audited. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** In 100 sampled firm-years, GPT4o's unassisted chain-of-thought accuracy summing All Core items is 4% ordered and 12% shuffled; GPT4o-mini with code execution reaches 100% in both. Table 2. These comparisons change model and tool access. ^f1

## Source check

Journal article; no model/trading replication.
