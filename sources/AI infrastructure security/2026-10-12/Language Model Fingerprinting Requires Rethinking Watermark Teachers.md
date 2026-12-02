---
type: source
kind: paper
title: "Language Model Fingerprinting Requires Rethinking Watermark Teachers"
author: ["Hwang, Jeongyeon", "Nasery, Anshul", "Oh, Sewoong", "Ok, Jungseul"]
issued: 2026-10-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04169"
doi: "10.48550/arXiv.2610.04169"
arxiv: "2610.04169"
accessed: 2026-10-12
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution","LLM output watermarks, spoofing and removal"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Language Model Fingerprinting Requires Rethinking Watermark Teachers

**Provenance.** Fresh original preprint, found by following the semantically conditioned watermark literature forward. Read [v1](https://arxiv.org/html/2610.04169v1), including utility reevaluation, training details and result tables. The arXiv DOI is marked pending registration.

**Who is behind it.** POSTECH and University of Washington researchers. Nasery and Oh also authored mlprints' adversarial critique. The paper proposes and grades its own improvement; peer review and independent reproduction were not established.

## Facts

- Reproducing the earlier Llama-3.1-8B fingerprint, "PPL" rises from 4.63 to 28.27 and the linguistic judge score falls from 7.76 to 3.73, while French task accuracy changes only 0.64 to 0.61 (Table 1, §4). As of 2026-10-03; original reevaluation of [[LLM Fingerprinting via Semantically Conditioned Watermarks]]. ^f1
- "KGW-NT" with q=30, δ=4 yields z=17.30±1.33 before deployment changes and 5.36±0.27 after one epoch of French WildChat tuning (Table 5, Appendix F). Detection aggregates 1,000 queries, at most 200 tokens each, using "detection threshold" z=4 (§6.1). As of v1; original experiments. ^f2

## Views

- Hwang et al. argue fingerprinting teachers should place a sparse watermark on tokens close to the base model's top prediction, because verification can accumulate weak signals across many queries. Their claimed quality/detectability improvement is supported by a finite grid of teacher settings and deployment transformations (§§5–6). ^v1

## Summary

The paper challenges an evaluation shortcut: small changes in task accuracy and output entropy can coexist with severe degradation of open-ended writing in the fingerprint domain. It reevaluates a published strong watermark teacher using external-reference perplexity and linguistic judgments. These measurements expose costs that matter to a legitimate user even if model-owner verification remains reliable.

Its proposed near-tie restriction uses the gap from the top predicted token to select where watermark bias is allowed. Unlike merely reducing watermark strength, it attempts to avoid promoting implausible continuations. A weak per-response signal can still be useful because the fingerprint verifier combines many outputs.

Four instruction models are tested, primarily in French, with a medical-domain extension. The paper compares watermark-teacher choices under quantization, pruning, decoding changes and a specified ordinary fine-tune. The example in f2 retains statistical detectability after tuning, with much less signal than before. This supports a particular engineering trade-off rather than resilience to unrestricted tampering.

The contribution is a better candidate and a correction to the evidence standard. Detector recall, query budget, legitimate writing quality and transformation severity belong on the same performance frontier. The paper does not provide an adaptive removal attack, a malicious serving test, or detection of an independently distilled student; those remain separate requirements.

## Key numbers

- PPL 4.63→28.27; judge 7.76→3.73; French accuracy 0.64→0.61 (Table 1; f1).
- Llama-3.1-8B near-tie z 17.30±1.33→5.36±0.27 after tuning; threshold 4 (Table 5; f2).
- Four model configurations, 1,000 verification queries and 500 writing prompts (§6.1).

## Methods and limits

- WildChat tuning is one epoch at learning rate 2×10⁻⁵ (Appendix F), not adversarial fingerprint unlearning.
- The nominal one-sided FPR near 3×10⁻⁵ needs calibration for the deployed aggregate statistic and repeated investigations.
- Quality judgments use another LLM and external-reference perplexity; these do not replace human assessment of useful task completion.
- No matched mlprints attack or selective-routing defense was tested.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
