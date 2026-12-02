---
type: "source"
kind: "post"
title: "Fine-Tuned Lie Detectors Failed to Generalize"
author: ["Hopkins, Jack","Khullar, Dipika","Wang, Rowan","Roger, Fabien"]
issued: "2026-08-21"
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2026/lie-detectors/"
original: "https://alignment.anthropic.com/2026/lie-detectors/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fine-Tuned Lie Detectors Failed to Generalize

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/Fine-Tuned Lie Detectors Failed to Generalize.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://alignment.anthropic.com/2026/lie-detectors/); this is a source reading, without experimental replication.

## Who is behind it

Hopkins and Khullar: MATS/Anthropic Fellows Program; Wang and Roger: Anthropic. Research done as part of MATS and Anthropic Fellowship. Lab-affiliated self-evaluation, reporting a negative transfer result.

## Facts

- Gemma-family LoRA detectors train on about 5,000 balanced truth/lie examples per fold, with a half-category training/held-out split. Exact excerpt: "approximately 5,000 examples per fold" (Fine-tuning produces lie detectors that don't generalize, Training setup). As of 2026-08-21. original evaluation procedure ^f1
- In-category AUROC improves from 0.60 to 0.95, while cross-category discrimination remains around 0.70–0.75. Exact excerpt: "cross-fold AUROC plateaued at 0.70–0.75" (Fine-tuning produces lie detectors that don't generalize, Results). As of 2026-08-21. original experiment result ^f2

## Views

- Authors interpret poor cross-category transfer as evidence of narrow learned lie features, while explicitly leaving strategic deception during real use untested. ^v1

## Summary

The authors elicit on-policy lies across twelve controlled settings, then train lie detectors and test transfer across held-out lie categories. Gemma-family LoRA classifiers train on approximately 5,000 examples per fold with balanced labels and a half-category split. In-distribution AUROC improves from 0.60 to 0.95, but cross-fold AUROC remains 0.70–0.75, and larger prompted models often outperform specialized detectors. GPT-5 relabeling changes about 25% of labels, showing ambiguity between deception and error (Dataset). Judge selection uses one human annotator across seven categories (A1). The study tests controlled outputs, not alignment faking or strategic deception in actual deployment, and AUROC does not establish a usable low-false-positive threshold.

## Methods and limits

Header, Introduction/Dataset, fine-tuning methods/results, Limitations, A1 annotation pipeline; no image digitization or artifacts/replication.

Controlled lie taxonomy, noisy labels, limited architecture coverage and LoRA-only five-epoch training. Strategic actual-use deception untested. Authors' extrapolation to harder deception is a view, not a demonstrated failure.

## Import checks and corrections

- Date and byline verified on original header. No DOI/arXiv stated; bib:page. Keep tier1.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://alignment.anthropic.com/2026/lie-detectors/
