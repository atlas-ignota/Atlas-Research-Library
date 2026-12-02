---
type: "source"
kind: "paper"
title: "Correlated Errors in Large Language Models"
author: ["Kim, Elliot Myunghoon","Garg, Avi","Peng, Kenny","Garg, Nikhil"]
issued: "2025-06-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.07962"
arxiv: "2506.07962"
accessed: "2026-10-15"
license: "CC BY 4.0"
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

# Correlated Errors in Large Language Models

## Provenance
Read arXiv v1 measures/results and judging analysis, with delegated reader checking [ICML/PMLR publication](https://proceedings.mlr.press/v267/kim25e.html). Bib verified the preprint; PMLR expands Elliot Kim's byline to Elliot Myunghoon Kim. Versions consolidated here. Downloaded 0fd71aaa8a2be02e.txt. Found by correlated-errors search.

## Who is behind it
Cornell-led researchers, with Avi Garg listed independent. Support includes NSF, Cornell, Meta and Amazon research awards, plus Amazon API credits. Authors analyze ecosystem response datasets; provider relationships and unavailable training details limit causal explanations of similarity.

## Facts
- Datasets include 349 models on 12,032 questions and 71 on 14,042, plus 20 résumé evaluators (§§2–3). Its MCQ metric is “agreement rate when both models are wrong” (§3.1). As of June 2025; original cross-model analysis of leaderboard responses. ^f1
- Mean conditional same-wrong-answer agreement is “0.423” versus .127 random-wrong baseline on HuggingFace, and .600 versus 1/3 on HELM; 100% and 97.5% of pairs respectively exceed those baselines (§3.2). As of June 2025; original analysis. This is P(same answer | both wrong), not the probability the second model fails given the first failed. ^f2

## Views
- Kim and colleagues recommend calibrating evaluation bias separately for each model–judge pair with ground-truth data (§4). Shared developer/architecture and model accuracy are associated with agreement, but the analysis does not establish which shared training causes it. ^v1

## Summary
The study measures whether different models choose the same incorrect alternatives, adjusting its focus away from correct agreement between accurate models. Almost every pair agrees on wrong answers more often than a random-wrong-answer baseline. Shared developer and architecture are predictive, while measured features explain only part of the variation.

The judging exercise substitutes a judge model's answers for the correct answer key. Related models can receive inflated apparent accuracy. This illustrates a bias channel but differs from a monitor inspecting an actor's reasoning or tool trace. Résumé ratings add an application setting with human labels for a subset, while introducing subjectivity in the reference judgments.

The sixty-percent headline is particularly easy to misuse: both models' wrongness is already a condition of the metric. It says which wrong answer they share, not how often joint wrongness occurs. This is evidence of common error structure, complementary to binary coincidence measurements such as Nine Judges, rather than a direct actor-monitor escape rate.

## Key numbers
- 349×12,032; 71×14,042; résumé sample 20 models×1,800 pairs, 450 human-labelled (§§2–3).
- Conditional wrong agreement .423/.600; baselines .127/one-third; 100%/97.5% pair exceedance (§3.2; f2).

## Methods and limits
- Observational MCQ datasets, nonuniform plausibility of wrong options and item difficulty; résumé reference subjective. Similarity does not identify its training cause. No adversarial monitor experiment.
