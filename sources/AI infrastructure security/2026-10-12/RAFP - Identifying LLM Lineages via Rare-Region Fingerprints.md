---
type: source
kind: paper
title: "RAFP: Identifying LLM Lineages via Rare-Region Fingerprints"
author: ["Tsai, Yun-Yun", "Liang, Jia Hao", "Guo, Chuan", "Yang, Junfeng", "van der Maaten, Laurens"]
issued: 2025-05-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.12682"
doi: "10.48550/arXiv.2505.12682"
arxiv: "2505.12682"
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

# RAFP: Identifying LLM Lineages via Rare-Region Fingerprints

**Provenance.** One work first released as *RoFL: Robust Fingerprinting of Language Models* in May 2025; revised and renamed RAFP on 2026-07-14. Read [v2](https://arxiv.org/html/2505.12682v2) and its PDF, with the earlier v1 and mlprints implementation inspected by a parallel reader.

**Who is behind it.** Columbia, MIT and Meta-affiliated researchers; the first author's work occurred during a Meta internship. It proposes noninvasive model-lineage identification and evaluates its own method. No operational adopter or dedicated funding amount was verified.

## Facts

- Across four source models, the base-plus-two-task variant has SFT TPRs of 100%, 93.33%, 100%, 100%, and LoRA TPRs of 100% throughout (Table 3). "Rates are computed across 10 fingerprints." As of v2, 2026-07-14; original experiments. ^f1
- The newer "Filter Rejection Rate" experiment (Table 5) changes rejection from 100% without perplexity regularization to 20% at λ=0.1; reported base/SFT TPRs change from 100%/100% to 90%/80%. The filter uses the 95th-percentile perplexity of 1,000 ShareGPT prompts on Llama 2 7B (§6). As of v2; original measurements. ^f2

## Views

- Tsai et al. explain persistence through rare prompt regions receiving little downstream optimization signal (§4). They explicitly acknowledge that distillation, reparameterization, adversarial fine-tuning, and host filtering/postprocessing can weaken or erase verification (§8); no universal confidence level is supplied. ^v1

## Summary

RAFP extracts a fingerprint without changing the source weights. It searches rare prompt regions and optimizes prompts to elicit a characteristic low-probability response on both the source and selected derivatives. Joint optimization over multiple task adaptations improves persistence on other fine-tuned models. Because the weights are unchanged during fingerprint construction, the procedure does not itself impose a training-induced utility loss on the model.

The positive evidence concerns ordinary supervised and LoRA adaptation, quantization, prompt templates and decoding changes. This makes RAFP relevant to recognizing descendants of stolen weights after common customization. It does not establish identification of a separately initialized student trained only on source outputs: the paper acknowledges distillation as a stronger threat and reports no such matched test.

The updated perplexity experiment directly addresses an earlier evasion weakness. A host can reject the strange prompts created by fingerprint search. Including prompt likelihood in the search objective reduces rejection, but trades away some reported detection persistence. Its threshold and tested source model are specific; host utility on a varied legitimate workload is not a separately reported outcome of that table.

The paper's name and version must travel with any claim. [[Are Robust LLM Fingerprints Adversarially Robust]] evaluates earlier RoFL, and the inspected mlprints implementation lacks the newer perplexity regularizer. Treating that experiment as a defeat of July 2026 RAFP would conflate two methods.

## Key numbers

- Four tested sources: Llama 2 7B/13B, Llama 3 8B and Mistral 7B; ten fingerprints per source (Table 3; f1).
- PPL regularization λ=0.1: 20% rejection, 90% base TPR, 80% SFT TPR (Table 5; f2).
- λ=0.3: 10% rejection, 90%/60% base/SFT TPR (Table 5).
- 1,000 natural prompts calibrate the 95th-percentile filter (§6; f2).

## Methods and limits

- Small fingerprint sets and selected derivative families do not establish deployment-wide recall or false-positive behavior over the open model ecosystem.
- Table 5 lists rejection and TPR separately. Their relationship should be reproduced before combining them into an end-to-end accepted-query detection rate.
- The local theoretical lemma analyzes one gradient update under assumptions; it is not a proof against arbitrary adversarial retraining.
- Secret prompts still require a reachable interface that returns representative outputs. Selective routing is outside the demonstrated guarantee.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
