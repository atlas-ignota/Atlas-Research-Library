---
type: source
kind: paper
title: "Distillation Robustifies Unlearning"
author: ["Lee, Bruce W.", "Foote, Addie", "Infanger, Alex", "Shor, Leni", "Kamath, Harish", "Goldman-Wetzler, Jacob", "Woodworth, Bryce", "Cloud, Alex", "Turner, Alexander Matt"]
issued: 2025-06-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.06278"
arxiv: "2506.06278"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","Unlearning robustness and capability recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Distillation Robustifies Unlearning

**Provenance.** Original UNDO defense paper, NeurIPS 2025. Read arXiv v3 dated 2025-10-24, WMDP results, limitations and compute appendix directly and with a reading subagent. Helper verified arXiv metadata. Conference DOI identified in proceedings by the reading subagent: 10.52202/085713-2963; not separately helper-verified. Full text wanted.

**Who is behind it.** MATS-led collaboration with Penn, MIT and Brown affiliations. Authors evaluate their own method. Acknowledgments name compute/funding facilitators without identifying an institutional funding source in the passage read.

## Facts

- The "60-80% of the compute" result concerns synthetic-language/arithmetic settings, not a frontier-model demonstration (abstract, sections 5-6). Original, October 2025 version. ^f1
- WMDP uses Gemma-2-2B, 300M distillation tokens, and reports "4.88% lower on MMLU" on average; robustness/utility tradeoffs are similar to baselines in this setting (section 6). Original, same version. ^f2
- WMDP distillation takes about "7 hours on one H200"; recovery is evaluated through 500 updates (Appendix E, WMDP evaluation). Original, same version; defender time, not attacker time. ^f3

## Views

- Lee et al. argue that distilling a suppressed teacher can avoid transferring some latent capability and may fit existing distillation workflows (sections 6-8). They acknowledge substantial cost and utility tradeoffs in the realistic setting. ^v1

## Summary

UNDO applies unlearning before distillation into another model. Its motivation is that matching visible behavior may transfer desired skills without transferring all of the teacher's hidden capability. The experiments include controlled synthetic domains and a more realistic proxy-knowledge benchmark, with materially different results.

This is a substantive positive direction because it changes the model-construction process rather than adding another refusal layer. It also illustrates why positive synthetic evidence should remain attached to its setting. A method that approaches retraining in a controlled task may still face data, compute and utility difficulties in a broad language model.

The strategic question is whether the resulting barrier exceeds an adversary's cheapest route to useful competence. That requires considering recovery from the student's own weights, further distillation, inference-time information and capabilities that remain useful outside the removed facts. It also requires comparing the added defender cost with the deployment benefit. A method can be technically more robust yet unattractive if retained capability or production costs deteriorate too much.

The realistic experiment supports incremental robustness, while leaving frontier-scale feasibility unresolved. It should not be summarized as either complete deletion or a failed research direction. EQ-2 would benefit from an independent large-model replication that preserves deployment-relevant utility and includes adaptive recovery and retrieval-assisted attacks.

## Key numbers

- WMDP: 2B, 300M distillation tokens, about seven H200-hours (section 6, Appendix E).
- Average reported MMLU decrease 4.88%; 500-update recovery evaluation.

## Methods and limits

Teacher suppression followed by student distillation; synthetic and WMDP tests. WMDP tradeoff resembles baselines; no frontier-scale or comprehensive adaptive-attack assurance. Quoted MMLU percentage wording is the source's; do not infer relative versus absolute normalization beyond its tables.
