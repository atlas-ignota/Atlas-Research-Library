---
type: "source"
kind: "paper"
title: "Great Models Think Alike and this Undermines AI Oversight"
author: ["Goel, Shashwat","Strüber, Joschka","Auzina, Ilze Amanda","Chandra, Karuna K","Kumaraguru, Ponnurangam","Kiela, Douwe","Prabhu, Ameya","Bethge, Matthias","Geiping, Jonas"]
issued: "2025-02-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.04313"
arxiv: "2502.04313"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Great Models Think Alike and this Undermines AI Oversight

## Provenance
Read arXiv v2 (June 12, 2025), especially judge similarity, partial correlations and limitations, with delegated reading of complementary capability analyses. Bib verified first issuance; byline restores Strüber's diacritic omitted by helper. Downloaded 8762f3ebfe0a7c36.txt. Found backward from Kim et al.

## Who is behind it
Authors at Tübingen/ELLIS/Max Planck, IIIT Hyderabad and Contextual AI/Stanford, among listed affiliations. Support includes Tübingen AI Center, German public research funding and Open Philanthropy/Good Ventures. Research paper, not a model-monitor deployment evaluation; affiliations include an AI vendor.

## Facts
- The judge study uses nine judges, 39 evaluated models and 8,707 filtered MMLU-Pro questions (§3). Judges inspect open-form answers without reference solutions; CAPA similarity uses parallel MCQ responses. As of June 2025; original experiment. The authors warn it is “held-out LM as the judge” (§3). ^f1
- Similarity–judgment-score partial correlations controlling for accuracy range .35–.65 (including “0.35” in the table) across judges (Table 2). Qwen2.5-72B judges the 7B Qwen at 71% versus Llama-3.1-70B at 67%, despite MCQ accuracies of 41% versus 51% (§3.2). As of v2; original measurements, not a causal intervention. ^f2

## Views
- Goel and colleagues argue model affinity can undermine evaluation and weak-to-strong supervision. They explicitly leave causality open: “without harming capabilities” (§7). ^v1

## Summary
CAPA measures chance-adjusted probabilistic answer agreement, distinguishing different wrong answers while accounting for expected agreement from accuracy. It provides a functional similarity measure rather than treating vendor or architecture as similarity itself.

Models receive more favorable judge scores when their responses resemble the judge's own knowledge and mistakes. Controlling for measured accuracy reduces but does not remove this relationship. The explicit Qwen–Llama ranking reversal shows why simply holding out the judge model from an evaluation does not necessarily remove bias. Complementary supervisor knowledge also predicts larger weak-to-strong gains in the paper's separate training study.

This supports evaluating the actual actor/monitor pair rather than relying on a different model name. It does not demonstrate strategic collusion or a dangerous-action escape frequency. Similarity is task dependent and the observational control for accuracy is not a causal manipulation that holds capability constant.

## Key numbers
- Nine judges, 39 models, 8,707 questions (§3; f1).
- Accuracy-controlled correlation .35–.65; illustrative judgments 71%/67% against MCQ accuracies 41%/51% (§3.2/Table 2; f2).

## Methods and limits
- MCQ similarity transferred to open-form judging; no reference solution supplied to the main judges. Significant association can retain residual confounding. No malicious actor, adaptive attack or demonstrated monitor independence.
