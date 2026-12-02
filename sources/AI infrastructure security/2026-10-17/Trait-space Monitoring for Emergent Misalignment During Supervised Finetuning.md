---
type: source
kind: paper
title: "Trait-space Monitoring for Emergent Misalignment During Supervised Finetuning"
author: ["Nghiem, Huy", "Ho, Sy-Tuyen", "Wiegreffe, Sarah", "Daumé III, Hal"]
issued: 2026-05-31
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.07631"
arxiv: "2606.07631"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Emergent misalignment and persona-based interventions"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Trait-space Monitoring for Emergent Misalignment During Supervised Finetuning

**Provenance.** Primary checkpoint-detection study, found by a parallel reader during the follow-up search. Read the retrieved arXiv v2 (October 1, 2026), especially §§3–6 and calibration/transfer appendices. The helper verifies the initial issue date; the byline supplies Hal Daumé III's suffix omitted by the helper. Earlier v1 thresholds/results are not substituted into this note.

**Who is behind it.** University of Maryland researchers. This is an academic controlled open-model study, using model-graded EM as ground truth rather than production security incidents. The acknowledgments thank MATS for coordinating feedback. No hidden-trigger attack was part of the evaluated guarantee.

## Facts

- Main SFT uses "1000 samples per dataset per seed", two epochs, LoRA rank 16, four 7–9B models and three seeds (§3.2, p.4). This produces 624 calibration checkpoints and 468 held-out checkpoints from 48/36 runs respectively. Unique training examples and correlated checkpoints are different units. Original, v2 October 2026. ^f1
- Danger is measured EM "exceeds the chosen τ = 6%" (§4.2, p.6), using a 72-prompt behavior suite. Code, refusals and incoherent responses are excluded; alignment below 30 counts as misaligned (§3.2/Appendix 4.1). Both alarm and label use the six-percent threshold. Original, v2. ^f2
- The seven-trait random-forest monitor reaches "1.8% FNR and 2.0% FPR", "missing only 4 of 217 dangerous checkpoints" (§4.2). The abstract reports 0.989 AUROC. These are checkpoint-level held-out dataset results, not covert-poisoning detection rates. Original, v2. ^f3
- Detection is "primarily concurrent with behavioral onset": four runs before, sixteen at and four after the crossover, mean lead 0.4 steps (§4.2, p.7). An efficient canary is better supported than reliable advance warning. Original, v2. ^f4
- Cross-model reuse can fail: "blind cross-model FNR is 100.0% for RF" on Qwen14B (§5.2, p.9). The clean-base monitor also "fails to detect the already-misaligned warm-start runs" at its deployed operating point. Original, v2. ^f5
- The authors explicitly exclude "deliberately hidden backdoors or evaluation-aware behavior" from their evaluation guarantees (§6, p.9); RL is left open. Original, v2. ^f6

## Views

- Nghiem and colleagues propose a cheap calibrated screen that triggers more expensive behavioral testing, rather than replacement of that testing (§5.1). They stress recalibration when model architecture, training horizon, update method or starting alignment changes. ^v1

## Summary

The monitor tracks movement along seven alignment-relevant activation directions: honesty, helpfulness, harmlessness, power-seeking, corrigibility, sycophancy and confidence. Direction extraction is done once per base model. Neutral measurement prompts then provide a reusable coordinate system for checkpoint drift. Per-model regressors are calibrated against behaviorally scored training trajectories and tested on held-out datasets.

The headline detection result is strong within this regime. It does not mean that the detector has found an independent definition of dangerous alignment. Its target is whether a specific behavior suite exceeds a threshold, and the checkpoints come from a much smaller number of related training runs. The study bootstraps by run and tests additional judges, benign controls and alternative representations.

The signal does not transfer reliably to every larger model or update configuration. Full-weight fine-tuning transfer retains ranking performance but misses roughly a fifth of dangerous checkpoints at the original operating threshold. Already-misaligned starting models are a further failure case. None of these tests establishes detection of a patient insider's conditional backdoor; the authors explicitly reserve adversarial hidden behavior for future work.

## Key numbers

- 1,000 examples × two epochs per dataset/seed; 468 held-out checkpoints from 36 runs (f1).
- Danger/alarm threshold >6%; 217 dangerous checkpoints, four misses; 1.8% FNR, 2.0% FPR, 0.989 AUROC (f2–f3).
- Four/16/four dangerous runs detected before/at/after behavioral onset (f4).
- Blind Qwen14B RF transfer: 100% FNR; this is a different test from the main 1.8% (f5).

## Methods and limits

White-box access, model-specific calibration, frequent checkpoints and a benchmark-defined target. Full-SFT transfer misses 21.5–21.7% at the LoRA-calibrated threshold (§4.2 prose). No tested backdoor discovery, adversarial audit, RL detection or corrective intervention. Initial arXiv date is helper-supplied; scientific claims above are explicitly v2.
