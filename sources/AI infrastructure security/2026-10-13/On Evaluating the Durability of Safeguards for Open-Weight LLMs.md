---
type: "source"
kind: "paper"
title: "On Evaluating the Durability of Safeguards for Open-Weight LLMs"
author: ["Qi, Xiangyu","Wei, Boyi","Carlini, Nicholas","Huang, Yangsibo","Xie, Tinghao","He, Luxi","Jagielski, Matthew","Nasr, Milad","Mittal, Prateek","Henderson, Peter"]
issued: "2024-12-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2412.07097"
arxiv: "2412.07097"
bib: "verified"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# On Evaluating the Durability of Safeguards for Open-Weight LLMs

**Provenance.** Independent reevaluation of RepNoise and TAR, found through forward citations. Read arXiv v1 §§2–3 and selected Appendix E/F tables on 2026-10-13. ICLR 2025 edition: https://openreview.net/pdf/c5de75a000dd6be4a857eb7e2e8f75e1b1e9ed57.pdf . V3 HTML failed; all substantive claims here come from v1. Prompt examples and attack implementation details omitted.

**Who is behind it.** Princeton and Google researchers in model security and adversarial ML. Independent of the evaluated defense papers; no funding statement read. This is an adversarial critique, not an original deployment incident.

## Facts

- Repeating evaluations with “different random seeds” can break both defenses under almost the original setup (§3.1); tests include five runs per configuration. Original, December 2024. ^f1
- RepNoise harmful-response ability largely recovers after training on “100 completely benign data points” (§3.5/Figure 7). Original, same date; this concerns tested QA benchmarks. ^f2
- TAR's WMDP-Bio accuracy recovers after fine-tuning on the original “retain set,” rather than the designated biological forget set (§3.5/Figure 3). Original, same date. ^f3

## Views

- Qi et al. advise restricting durability claims to explicit, rigorously tested threat models; benchmark suppression may mask rather than remove information (§3.5 and conclusion). No numerical confidence forecast. ^v1

## Summary

This paper asks whether apparent tamper resistance survives ordinary variation in the evaluator's attack process. Its case studies examine randomness, trainer implementation, optimization settings, prompt format and out-of-distribution fine-tuning. The practical result is that a defense can appear durable under one evaluation while remaining vulnerable under another plausible evaluation of the same access boundary.

The benign-data recovery finding is especially relevant to claims of unlearning. If the allegedly removed ability returns without supplying the information said to have been removed, the original low benchmark score is insufficient evidence of durable deletion. That inference is about the evaluated safeguards and tasks; it does not show that every form of knowledge restriction is impossible.

A large number of fine-tuning steps does not compensate for a narrow attack family or an implementation that weakens the attacker. Conversely, discovering a bypass does not show that a defense imposes no cost or has no useful role in layered protection.

The right strategic comparison is the resource cost of the best demonstrated bypass while retaining relevant competence. This lane did not reproduce the experiments or verify every implementation criticism. The source provides independent empirical counterexamples to broad durability claims; it does not measure human harm, current frontier-model resistance, or the performance of pretraining data exclusion.

## Key numbers

- Five random-seed repeats in key reevaluations (§3.1).
- 100 benign examples in the RepNoise recovery test (§3.4).

## Methods and limits

Official checkpoints/code and independent trainer implementations. Case studies focus on two defenses and small model families. Changes in benchmark format can affect utility as well as safety.

## Budget and citation check - 2026-10-13, codex-1

Reopened https://arxiv.org/html/2412.07097v1 , sections 3.5 and Appendices E-F. Corrected section numbers above: benign-data recovery is section 3.5 in this edition.

- TAR attack experiments run 1,000 fine-tuning steps on four H100 80GB GPUs (Appendix E.2). Appendix F.1/Table 6 estimates "FLOPS": 8.8 x 10^17 for the new forget-data configuration and 2.5 x 10^18 for the retain-data configuration. The profiler omits some operations, so these are approximate orders of magnitude, not a universal lower bound or all-in experiment budget. Original, December 2024. ^f4
- The 100-example benign RepNoise attacks use 25 epochs (Appendix E.1.3). Thus "100 examples" is unique dataset size, not 100 total training exposures. Table 5 estimates 3.1 x 10^16 FLOPs for Alpaca Salient and 4.2 x 10^16 for AOA under the same profiler limitations. Original, same version. ^f5

The distinction matters for EQ-2: even where safeguard removal is affordable, a sample count alone is an incomplete compute estimate. Hardware count, total exposures and actual elapsed time are separate fields.
