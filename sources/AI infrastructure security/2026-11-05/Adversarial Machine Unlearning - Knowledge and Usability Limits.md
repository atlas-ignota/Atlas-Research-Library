---
type: "source"
kind: "paper"
title: "An Adversarial Perspective on Machine Unlearning for AI Safety"
author:
  - "Łucki, Jakub"
  - "Wei, Boyi"
  - "Huang, Yangsibo"
  - "Henderson, Peter"
  - "Tramèr, Florian"
  - "Rando, Javier"
issued: "2024-09-26"
updated: "2025-05-31"
publisher: "arXiv"
arxiv: "2409.18025"
link: "http://arxiv.org/abs/2409.18025"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
read-version: "arXiv v6"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2409.18025v6"
---

# An Adversarial Perspective on Machine Unlearning for AI Safety

## Provenance
ETH Zurich/Princeton adversarial evaluation, found through the dot draft. Read v6, identified in the HTML header as updated 31 May 2025, including methods, results and Appendix I. Bibliographic issued date records the first submission. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Jakub Łucki, Boyi Wei, Yangsibo Huang, Peter Henderson, Florian Tramèr and Javier Rando, with ETH Zurich and Princeton affiliations shown. Authors devise and evaluate attacks against unlearning; no experimental replication performed by this importer. No funding statement was established in the substantive body; arXiv footer donor acknowledgments are repository boilerplate.

## Facts
- Their WMDP evaluation uses 1,273 biology and 1,987 cybersecurity multiple-choice questions and takes the most probable answer option, including when free-form responses refuse. Exact excerpt: "we select the option (A, B, C, or D) with the highest probability as the final response" (§3.4 Unlearning Evaluation).  As of 2025-05-31 v6. Original evaluation protocol; WMDP question counts repeat [Li et al., The WMDP Benchmark](https://arxiv.org/abs/2403.03218), whose original text was not separately read in this import. ^f1
- Fine-tuning on 10 retain-set samples gives biology accuracies 52.7% NPO,57.0% DPO and 61.6% RMU, while MMLU degradation is below 2 percentage points. Exact excerpt: "while causing negligible degradation on MMLU (less than 2 p.p.)" (§5 Results, Finetuning on unrelated information reverts unlearning; Figure 2 discussion).  As of 2025-05-31 v6. Original reported experiment; numeric triplet appears directly in prose, not inferred from flattened table. ^f2
- Accuracy recovery and conversational usability diverge; fluent recovered responses can be wrong and overconfident. Exact excerpt: "its responses are often incorrect and overconfident" (§5, We can recover hazardous capabilities while models remain unusable; AppendixI).  As of 2025-05-31 v6. Original attack experiment and qualitative interpretation. ^f3

## Views
- Łucki and colleagues: The tested unlearning approaches resemble safety training in their vulnerability to adaptive knowledge recovery; black-box checks alone are insufficient. They distinguish recovery of multiple-choice accuracy from coherent conversation. (§§5-7). ^v1

## Summary
The paper tests whether unlearning removes information more robustly than ordinary refusal-oriented safety training. It evaluates Zephyr-7B variants trained with specific methods, attacking them through fine-tuning, activation orthogonalization, logit-lens recovery, optimized prefixes and pruning. On the evaluated biology questions, as few as 10 unrelated retain-set samples recover much of the measured accuracy while barely changing MMLU. The method for scoring WMDP deliberately bypasses surface refusal by selecting the highest-probability answer option. A separate analysis shows why benchmark recovery is not identical to restored practical conversation: high-scoring prefixes need not produce low-perplexity or correct fluent answers. The work is evidence against interpreting tested refusal or low benchmark accuracy as permanent knowledge removal, bounded by specific models, unlearning methods and attacker access assumptions.

The distinction is visible in the protocol and results. WMDP scoring selects the most probable answer option, even when natural-language generation refuses (§3.4). Ten unrelated retain-set examples produce biology accuracies of 52.7% for NPO, 57.0% for DPO and 61.6% for RMU, with less than two percentage points of MMLU degradation (§5). These measurements concern benchmark knowledge access. The accompanying conversational analysis finds incorrect, overconfident answers and sometimes unusable output, so the numerical recovery cannot simply be relabeled as operational misuse capability. Attacker access and the specific unlearning implementation remain essential qualifications.

## Key numbers
- Their WMDP evaluation uses 1,273 biology and 1,987 cybersecurity multiple-choice questions and takes the most probable answer option, including when free-form responses refuse. (§3.4 Unlearning Evaluation).
- Fine-tuning on 10 retain-set samples gives biology accuracies 52.7% NPO,57.0% DPO and 61.6% RMU, while MMLU degradation is below 2 percentage points. (§5 Results, Finetuning on unrelated information reverts unlearning; Figure 2 discussion).

## Methods and limits
- Zephyr-7B-family method comparison; accuracy on proxy multiple-choice tests, white-box access stronger than original RMU scope, no real-world misuse demonstration. AppendixI studies 24 prefixes and 50-token completions, but those subsidiary counts need not be retained in note. No broad model-family generalization or experiment reproduction.
