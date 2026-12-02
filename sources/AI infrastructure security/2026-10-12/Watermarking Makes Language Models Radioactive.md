---
type: source
kind: paper
title: "Watermarking Makes Language Models Radioactive"
author: ["Sander, Tom", "Fernandez, Pierre", "Durmus, Alain", "Douze, Matthijs", "Furon, Teddy"]
issued: 2024-02-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.14904"
doi: "10.48550/arXiv.2402.14904"
arxiv: "2402.14904"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Watermarking Makes Language Models Radioactive

**Provenance.** NeurIPS 2024 spotlight work. Read [arXiv v2](https://arxiv.org/html/2402.14904v2), revised 2024-10-25, with the [official code](https://github.com/facebookresearch/radioactive-watermark). Found through watermark-distillation citations.

**Who is behind it.** Meta FAIR, École polytechnique and Inria researchers in watermarking/statistics. It provides original controlled experiments and statistical tests. It is not an investigation of actual unauthorized frontier-model training.

## Facts

- Open-weight, unsupervised detection reaches p<10⁻⁵ at 5% watermarked instruction data (§5.4). In the "closed-model setting", detection scores 600,000 tokens after filtering/deduplicating approximately 1.5 million generated tokens (§5.3), described there as about 10⁴ queries. As of v2; original measurements. ^f1
- A second OASST1 fine-tune "does not remove all traces" (§6.3): at initial 10% contamination, mean log₁₀(p) changes −15→−8 in open/unsupervised detection (Table 8). As of v2; original limited purification test. ^f2
- Without "De-duplication", the unwatermarked closed-model null test has mean p<10⁻³⁰; with it, 0.42±0.30 (Table 4). As of v2; original calibration experiment demonstrating a false-positive artifact. ^f3
- The training experiment mixes approximately 100,000 instruction pairs/14 million tokens at marked shares 0%, 1%, 5%, 10%, 50%, 100% (§5.1); closed/unsupervised detection reaches p<10⁻⁵ at at least 10% contamination in the reported setup (§5.5). Quote: "at least" (§5.5). As of v2; original experimental setup and result. ^f4

## Views

- Sander et al. argue weak watermark residuals can reveal use of marked synthetic training data even where ordinary text-watermark detection is inadequate. Their confidence depends on watermark configuration, training process, contamination and detector access; they explicitly reject a universal 5% sufficiency threshold (Appendix A). ^v1

## Summary

Radioactivity is defined here as detectable use of watermarked text in subsequent training. The authors produce marked synthetic instructions using Llama-2-Chat and train a separate Llama-1 base on mixtures of marked and unmarked instructions. This setup deliberately separates data inheritance from starting with the teacher's weights.

The detector uses watermark-window statistics with careful filtering and deduplication. Open-model access allows scoring candidate continuations directly. Closed-model access instead needs many generated outputs. Knowledge of the exact contaminated examples improves power; the unsupervised version works with fresh marked examples that share possible watermark windows.

The study shows a positive route to identifying some teacher-output training. It also illustrates why broad claims need denominators and access conditions. The abstract's 5% example applies to open/unsupervised detection, not a tiny remote-API query budget. The body reports a substantial token budget for closed detection. Appendix A gives a looser roughly 1,000-query statement, so actual planning should reproduce the specified experiment rather than assume the cheaper number.

A further ordinary fine-tune weakens but does not eliminate traces in the reported purification test. That does not contradict removal of ordinary text-level watermark generation: detecting weak training residuals across large aggregates is a different objective.

## Key numbers

- Training mixture: approximately 100,000 instruction pairs/14 million tokens; marked shares 0%, 1%, 5%, 10%, 50%, 100% (§5.1; f4).
- Closed detection: 600,000 scored tokens from approximately 1.5 million outputs, about 10⁴ queries as stated in §5.3; f1.
- Purification mean log₁₀(p) −15→−8 (Table 8; f2).
- Null closed p<10⁻³⁰ without deduplication versus 0.42±0.30 with it (Table 4; f3).

## Methods and limits

- This identifies training-data exposure, not shared weight ancestry, model ownership or direct authorship of a particular output.
- Closed/unsupervised detection is weaker than open/unsupervised detection; no universal contamination fraction is established.
- Purification is a limited ordinary tuning experiment, not watermark-aware adversarial removal.
- Host-side rewriting, routing and access denial are not covered; no live response-system false-alarm rate is supplied.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
