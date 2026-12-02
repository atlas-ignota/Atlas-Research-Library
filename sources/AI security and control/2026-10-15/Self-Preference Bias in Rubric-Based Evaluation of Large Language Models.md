---
type: "source"
kind: "paper"
title: "Self-Preference Bias in Rubric-Based Evaluation of Large Language Models"
author: ["Pombal, José","Rei, Ricardo","Martins, André F. T."]
issued: "2026-04-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.06996"
arxiv: "2604.06996"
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

# Self-Preference Bias in Rubric-Based Evaluation of Large Language Models

## Provenance
Read IFEval setup, conditional error metric, Table 1 and committee results, with delegated reading of the full limitations. Bib verified v1. Downloaded 14096e888521a4b7.txt. Found through 2026 judge-bias search. HealthBench is discussed as a separate model-referenced setting, not independent medical ground truth.

## Who is behind it
Authors list Sword Health, Lisbon/Instituto de Telecomunicações, TransPerfect and ELLIS affiliations; Portuguese/EU public research support. Mix of academic and commercial evaluation interests. Original preprint benchmark, not evidence of intentional collusion.

## Facts
- Twelve models act as generators/judges on IFEval's 541 prompts, with programmatically checkable requirements (§§2–3). The false-acceptance calculation is restricted to cases “among rubrics that a generator objectively fails” (§2.1). As of April 2026; original study with objective reference checks for this dataset. ^f1
- Table 1 gives GPT-5 self/family HSPP ratios “1.47”/1.16, and GPT-oss-120B family ratio 1.50. As of April 2026; original relative conditional false-acceptance measurements, not 47% or 50% absolute failure rates. ^f2

## Views
- Pombal, Rei and Martins find five-family majority committees improve accuracy and reduce self-preference, “though it does not fully eliminate SPB” (§3). They view rubrics as more robust than pairwise comparison but still biased. ^v1

## Summary
The design separates objectively failed rubric items from successful ones before asking whether a judge erroneously accepts its own or a related model's output more frequently than unrelated outputs. This is closer to the conditional monitor miss question than agreement over all easy and hard tasks.

Self- and family-preference survives the use of programmatic reference checks. The GPT-5 ratio of 1.47 means its false acceptance on its own objectively failing outputs is 1.47 times the relevant unrelated-output comparison; it does not establish an absolute escape probability. Family committees reduce this asymmetry but leave residual bias.

The HealthBench extension uses a model committee as reference, so its apparent clinical-score effects require a different level of confidence. Neither dataset contains a strategically deceptive agent optimized against its monitor. The evidence supports pair-specific false-acceptance testing, while leaving adversarial control performance open.

## Key numbers
- 12 models, 541 IFEval prompts (§§2–3; f1).
- GPT-5 relative HSPP self 1.47/family 1.16; GPT-oss-120B family 1.50 (Table 1; f2).

## Methods and limits
- Conditional ratios depend on which outputs objectively fail, comparison-pool composition and rubric design; no absolute miss rate inferred. HealthBench uses model-derived reference judgments. No strategic evasion or collusion demonstrated.
