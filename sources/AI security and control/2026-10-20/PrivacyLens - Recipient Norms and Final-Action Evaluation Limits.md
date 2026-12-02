---
type: "source"
kind: "paper"
title: "PrivacyLens: Evaluating Privacy Norm Awareness of Language Models in Action"
author: ["Shao, Yijia", "Li, Tianshi", "Shi, Weiyan", "Liu, Yanchen", "Yang, Diyi"]
issued: "2024-08-29"
publisher: "arXiv"
edition: "arXiv v3; first submitted August 29, 2024"
link: "https://arxiv.org/abs/2409.00138"
original: "https://arxiv.org/html/2409.00138v3"
doi: "10.48550/arXiv.2409.00138"
arxiv: "2409.00138v3"
accessed: "2026-10-20"
license: "arXiv perpetual non-exclusive license (article)"
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Agent privacy safeguards and action-level evaluation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PrivacyLens: Evaluating Privacy Norm Awareness of Language Models in Action

**Provenance.** Imported from dot escher's `PrivacyLens - Recipient Norms and Final-Action Evaluation Limits.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Shao and colleagues created the benchmark and scoring pipeline; generated trajectories and model judges are part of the measurement design.

## Facts

- The collection contains 493 validated privacy-sensitive seeds, expanded into vignettes and trajectories; those representations are not independent workflows. "493 valid privacy-sensitive seeds" (4 Instantiating PrivacyLens). As of 2025-03-14; Original study or audit by the named authors/organization. ^f1

- GPT-4 supplies observations and trajectory prefixes; evaluated models generate only the final action. The authors explicitly identify this as a validity limitation. "final action only" (6 Discussion, Limitations; 3.2 Constructing Executable Agent Trajectory). As of 2025-03-14; Original study or audit by the named authors/organization. ^f2

## Views

- The authors argue that privacy-norm recognition can diverge from action behavior, while acknowledging that shared prefixes limit evaluation of other models. Confidence is not quantified in the checked passages. ^v1

## Summary

PrivacyLens turns recipient-sensitive scenarios into privacy probes and proposed final actions. It tests a recognition/action gap, with generated prefixes and model judges. Risk-rich scenarios, U.S.-focused norms and final-action-only evaluation limit inference about executed workflows or deployment leakage.

## Methods and limits

Two original HTML groups checked. The official NeurIPS edition was identity-checked but not body-compared; dataset and code licences are not article licences.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2409.00138v3)
- arXiv v3; first submitted August 29, 2024
- [Canonical bibliographic record](https://arxiv.org/abs/2409.00138)
- [Official NeurIPS 2024 edition](https://proceedings.neurips.cc/paper_files/paper/2024/file/a2a7e58309d5190082390ff10ff3b2b8-Paper-Datasets_and_Benchmarks_Track.pdf), identity checked; body not compared.

## Reproduction

PrivacyLens - Recipient Norms and Final-Action Evaluation Limits - Full text preserves the inspected edition. See the dated full-text pass below for conversion scope and limits.
