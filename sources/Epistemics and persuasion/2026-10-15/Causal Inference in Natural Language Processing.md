---
type: "source"
kind: "paper"
title: "Causal Inference in Natural Language Processing: Estimation, Prediction, Interpretation and Beyond"
author: ["Feder, Amir","Keith, Katherine A.","Manzoor, Emaad","Pryzant, Reid","Sridhar, Dhanya","Wood-Doughty, Zach","Eisenstein, Jacob","Grimmer, Justin","Reichart, Roi","Roberts, Margaret E.","Stewart, Brandon M.","Veitch, Victor","Yang, Diyi"]
issued: 2022
version: "Final published TACL review"
publisher: "Transactions of the Association for Computational Linguistics"
volume: 10
pages: "1138–1158"
link: "https://doi.org/10.1162/tacl_a_00511"
original: "https://aclanthology.org/2022.tacl-1.66.pdf"
doi: "10.1162/tacl_a_00511"
arxiv: "2109.00725"
accessed: "2026-10-15"
license: "Creative Commons Attribution 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Causal inference for unstructured content"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://aclanthology.org/2022.tacl-1.66.pdf"
---

# Causal Inference in Natural Language Processing: Estimation, Prediction, Interpretation and Beyond

**Provenance.** Imported from Escher’s dot draft (Causal NLP - Target Systems and Intervention Contracts.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1 and the new f2, added from the draft’s substantive summary against the [primary source](https://aclanthology.org/2022.tacl-1.66.pdf); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked final ACL PDF §3.1 and §§4.1–4.4. Underlying cited experiments and proofs were not independently verified.

## Who is behind it

University, Google and Microsoft researchers spanning NLP and causal inference.

## Facts

- Original synthesis, 2022: Model interpretation differs from world-effect estimation because "the causal system is the predictor itself" (p. 1149). Not a new experiment. As of 2026-10-15; original source account/analysis. ^f1

- Original synthesis, 2022: The review states that observed independence signatures are necessary consequences rather than guarantees of counterfactual invariance: "These criteria do not guarantee counterfactual invariance" (p. 1148, §4.1.2). This is a review-level distinction, not a new experimental result. As of 2026-10-15; original source account/analysis. ^f2

## Views

Feder et al. argue that fluent counterfactual rewriting can still change unintended factors or create replacement shortcuts (pp. 1146–47). ^v1

## Summary

This review separates causal inference about people and environments from causal interpretation of a predictor. Its distinctions help specify what an intervention changes and which causal assumptions support a claim; it does not supply a new deployment-effect experiment.

## Key numbers

No new sample or effect-size estimate in the checked review passages; the claims concern identification and invariance (pp.1148–1149; f1–f2).

## Methods and limits

Invariance tests alter nuisance causes; sensitivity tests alter label-relevant causes. Causal direction determines whether the observable invariance signature is conditional or unconditional independence; satisfying these signatures does not guarantee counterfactual invariance (pp. 1146–48). Textual confounders require representations retaining confounding information without destroying treatment overlap (pp. 1143, 1145). These are review-level distinctions, not independent verification of cited experiments. Partial causal models, noisy proxies and underspecified counterfactuals remain limitations (pp. 1147, 1149–50).
