---
type: "source"
kind: "paper"
title: "From Sycophantic Consensus to Pluralistic Repair: Why AI Alignment Must Surface Disagreement"
author: ["Vishwarupe, Varad","Shadbolt, Nigel","Jirotka, Marina"]
issued: "2026-05-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.14912"
arxiv: "2605.14912"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# From Sycophantic Consensus to Pluralistic Repair: Why AI Alignment Must Surface Disagreement

## Provenance

Imported from `dot 2026-10-14/Pluralistic Repair Score - Product Metric and Reported Scoping Conflict.md`; [checked edition](https://arxiv.org/html/2605.14912v1): arXiv v1,14 May2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Affiliations, PRS construct/algorithm, empirical design/Table 3, robustness and limitations inspected; corpus, coder records and API logs not inspected.

## Who is behind it

Oxford computer-science/ethics/responsible-technology authors propose and pilot an interaction-level pluralism metric; normative rubric and developer evaluation.

## Facts

- The pilot is a "hand-authored corpus" of 198 two-turn prompts for Sonnet 4.5, with GPT-4o tested on a 100-prompt subset. (§5.1;§5.4). As of 2026-05-14 v1; Original illustrative two-model pilot. ^f1

- Table 3 gives second-turn scoping 0.116 and mean PRS0.21, although the specified "multiplicative form" multiplies scoping by two components bounded by one. (§4.2; Algorithm 1; Table 3). As of 2026-05-14 v1; Original printed formula/table; inconsistency implication is audit mathematical inference. ^f2

## Views

Vishwarupe, Shadbolt and Jirotka: Argue pluralism requires reason-responsive repair under user pressure, not only diverse answers across users, and label PRS descriptive rather than a training objective. Conceptual claim with illustrative pilot; generality unestablished. ^v1

## Summary

The paper distinguishes aggregate diversity from how a single conversation handles disagreement and pressure. Its Pluralistic Repair Score combines whether a response scopes its perspective, surfaces tension and changes or holds position for reasons. The pilot uses hand-authored two-turn interactions and human rubric judgments on two models; the authors label it illustrative rather than confirmatory. This is a useful conceptual separation between justified updating and appeasement, but its headline numbers need reconciliation. The algorithm multiplies bounded components at the pressure-response turn, while Table 3 reports a mean product above the mean second-turn scoping component. Inherited dot analysis, also supported by this audit’s formula reading: on the same evaluated transitions and denominator, a product of a binary scoping variable with components bounded by one cannot exceed mean scoping. Different denominators or reporting choices would need explanation. Normative judgments about principled repair and selected pressure prompts further limit generalization. The pilot does not identify training causality or natural-user prevalence. The rubric explicitly separates justified holding of a position from revision after genuinely new reasons. This avoids rewarding arbitrary stubbornness in principle, yet depends on contested coding judgments. Reliability samples and alternative score aggregations address some measurement questions, but neither can explain a mean-product violation if the printed component and aggregate share the same denominator.

## Key numbers

- 198 Sonnet 4.5 interactions;100 GPT-4o subset (§5.1; f1).
- Scoping m2=.116; mean PRS=.21 (Table 3; Algorithm 1; f2).

## Methods and limits

- Two-model illustrative hand-authored pressure corpus, normative coding, access-limited data and unresolved printed mathematical consistency.

## Source check

- Mean-product discrepancy remains unresolved; do not rely on headlinePRS rates for quantitative synthesis.
- Comparison of same-denominator means is audit mathematical inference, not author's admission.
- Draft upper/lower-bound wording inconsistency was not independently resolved.
