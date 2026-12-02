---
type: source
kind: paper
title: "Sandcastles in the Storm: Revisiting the (Im)possibility of Strong Watermarking"
author: ["Harel-Canada, Fabrice Y", "Erol, Boran", "Choi, Connor", "Liu, Jason", "Song, Gary Jiarui", "Peng, Nanyun", "Sahai, Amit"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2025.acl-long.1436"
doi: "10.18653/v1/2025.acl-long.1436"
arxiv: "2505.06827"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM output watermarks, spoofing and removal"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://doi.org/10.18653/v1/2025.acl-long.1436"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Sandcastles in the Storm: Revisiting the (Im)possibility of Strong Watermarking

**Provenance.** ACL 2025, July, pp. 29698–29735; [arXiv v1](https://arxiv.org/html/2505.06827v1), first 2025-05-11. Read the proceedings record and experimental sections/tables. Found by following critiques of Watermarks in the Sand.

**Who is behind it.** UCLA researchers spanning NLP and cryptography. Original empirical test of a theoretical attack's assumptions; author-selected mutation strategies and evaluators remain a source of uncertainty.

## Facts

- Best overall quality-classification F1 is 77.38% for "MutationOracle+FT" on 795 human-annotated perturbations (§4.2/Table 2). As of the 2025 work; original measurements. The abstract loosely calls the 77% metric accuracy; Table 2 identifies F1. ^f1
- Mean final removal success across tested conditions is 26.13%, reduced to an estimated 10.47% after sampled human quality review (Table 3). The caption states "59.52% of successfully attacked texts have degraded quality." As of v1; original experiments and review-based correction. ^f2

## Views

- Harel-Canada et al. argue practical output-watermark removal faces slow mixing and unreliable quality control, so idealized impossibility should not be treated as an operational guarantee of cheap evasion. Their conclusion concerns tested finite-budget attacks, not a proof of universal watermark security (§§4–5). ^v1

## Summary

The study tests two assumptions behind [[Watermarks in the Sand - Impossibility of Strong Watermarking for Generative Models]]: that repeated accepted changes quickly erase dependence on an original response, and that an automated evaluator can accurately preserve quality. It considers edits ranging from word substitutions to whole-document paraphrases.

The results qualify an overly simple removal story. In a lineage-distinguishing experiment, strong evaluators continue to associate mutated texts with their starting responses within the tested budgets. Separately, automated quality assessors misclassify a substantial share of edits. Repeated acceptance errors can make a final output worse even when each step appeared acceptable to the attack's oracle.

Watermark detector failure is consequently not the same outcome as a useful undetectable answer. The paper estimates the latter by reviewing samples of successful removals and discounting the raw attack success accordingly. That correction materially lowers the mean reported success rate. It is an estimate from sampled human reviews, not exhaustive human verification of every output.

This supplies an evidence standard rather than a vindication of all watermarks. The same task, adversarial budget, detector threshold and usefulness criterion should travel together. Removing a statistical mark from flexible creative prose and preserving a consequential code or scientific answer may have different costs. Nor does this study negate targeted stealing attacks, which use additional watermark information rather than the same generic random walk.

## Key numbers

- Quality-oracle overall F1 77.38%, 795 annotated perturbations (Table 2; f1).
- Final ASR 26.13%; human-quality-corrected estimate 10.47% (Table 3; f2).
- 59.52% average degradation among reviewed successful removals (Table 3; f2).

## Methods and limits

- Tested watermark families are KGW, SIR and Adaptive; sampled review fractions and budgets vary by condition.
- The 10.47% result is re-estimated by multiplying condition-specific final ASR by reviewed quality-preservation share.
- A finite-budget attack failing does not refute a conditional theorem; detecting similarity to starting text is also a mixing proxy.
- It does not establish resistance to arbitrary paraphrasing, distillation, retraining or malicious-host routing.
