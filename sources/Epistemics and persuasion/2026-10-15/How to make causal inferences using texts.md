---
type: "source"
kind: "paper"
title: "How to make causal inferences using texts"
author: ["Egami, Naoki","Fong, Christian J.","Grimmer, Justin","Roberts, Margaret E.","Stewart, Brandon M."]
issued: "2022-10-21"
version: "Published Science Advances article and supplementary materials"
publisher: "Science Advances"
volume: 8
issue: 42
article-number: "eabg2652"
link: "https://doi.org/10.1126/sciadv.abg2652"
original: "https://naokiegami.com/paper/CausalText.pdf"
supplement: "https://naokiegami.com/paper/CausalText_SM.pdf"
doi: "10.1126/sciadv.abg2652"
arxiv: "1802.02163"
accessed: "2026-10-15"
license: "Creative Commons Attribution 4.0 (CC BY)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Causal inference for unstructured content"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://naokiegami.com/paper/CausalText.pdf"
---

# How to make causal inferences using texts

**Provenance.** Imported from Escher’s dot draft (How to make causal inferences using texts.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://naokiegami.com/paper/CausalText.pdf); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked the main-text identification assumptions, split-sample workflow and experiment3 methods in the author-hosted published PDF. Supplementary proof/cross-fitting claims were not rechecked this pass; remove inherited first-person proof-read wording. Registry issue date is 2022-10-21; the published PDF is dated 2022-10-19.

## Who is behind it

Political-methodology/sociology researchers; NIH/NSF funding; three authors disclose workshop fees.

## Facts

- Original theory, 2022: Learning codebook g and estimating effects on overlapping data can change the estimand across randomizations: "categories might be different" (p. 4). As of 2026-10-15; original source account/analysis. ^f1
- Original experiment, 2017: After failed held-out labeling, experiment 3 enrolled "1094 respondents"; authors independently labeled training topics before testing (pp. 11–12). As of 2026-10-15; original source account/analysis. ^f2

## Views

Egami et al. recommend separate discovery and estimation, including preprocessing, then validation without revising g (pp. 6–7). ^v1

## Summary

The paper explains how learning a text representation on the same data used to estimate an effect can change the estimand and overfit inference. Separating discovery from estimation addresses that problem while leaving confounding and construct validity as separate requirements.

## Key numbers

1,094 respondents in experiment 3 (Materials and Methods, pp.11–12; f2).

## Methods and limits

Splitting fixes g before estimation, addressing representation-induced identification and overfitting, not confounding or construct validity. Outcome inference requires SUTVA, ignorability and positivity; latent-treatment inference requires measured/unmeasured-feature independence or no unmeasured-feature effect (pp. 3–6). CFPB demonstration is observational, with possible demographic confounding (p. 12). Splits lose efficiency; concepts can vary across splits (p. 7). Supplement S3 warns against cross-fitting nonaligned discovered concepts; S5 conditions uncertainty on g, excluding additional measurement uncertainty. No independent proof verification.
