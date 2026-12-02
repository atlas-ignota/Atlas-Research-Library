---
type: source
kind: paper
title: "LLM Fingerprinting via Semantically Conditioned Watermarks"
author: ["Gloaguen, Thibaud", "Staab, Robin", "Jovanović, Nikola", "Vechev, Martin"]
issued: 2025-05-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.16723"
doi: "10.48550/arXiv.2505.16723"
arxiv: "2505.16723"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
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

# LLM Fingerprinting via Semantically Conditioned Watermarks

**Provenance.** Original fingerprinting paper, read in [arXiv v3](https://arxiv.org/html/2505.16723v3), revised 2026-02-19, and the [ETH publication record](https://www.sri.inf.ethz.ch/publications/gloaguen2025fingerprint), which identifies an ICLR 2026 oral. Earlier versions and the domain-watermark name refer to the same work.

**Who is behind it.** ETH Zurich's Secure, Reliable, and Intelligent Systems lab, with expertise in watermarking and model security. The authors also developed watermark stealing. This is their proposed defense and own evaluation; no operational adoption was verified.

## Facts

- Table 2 reports FSR 1.0 for their method on all three tested models after Alpaca, Dolly and OpenMathInstruct full/LoRA tuning, as well as listed pruning, quantization and paraphrasing changes. Detection uses "1000 different queries" capped at "200 tokens" (§5 experimental setup). As of v3; original experiments. ^f1
- The fingerprint is deliberately limited to a semantic domain: the medicine-domain instruction-tuning experiment has "FSR is consistently 1.0" (§B.3/Figure 5). Math-domain verification outside its domain does not detect the signal (§C.5/Figure 9). As of v3; original measurements. ^f2

## Views

- Gloaguen et al. argue broad semantic query domains and signals spread across ordinary-looking responses offer greater stealth and robustness than fixed atypical trigger/response pairs. Aggregating replies can recover weakened signals (§§3–5); their confidence is experimental within the listed transformations, not an adversarial-host guarantee. ^v1

## Summary

This method distills a decoding watermark into model weights only on a selected semantic domain, such as French. A regularization loss keeps off-domain behavior near the unmarked teacher. Verification samples fresh prompts from the domain and combines output statistics, rather than depending on one exact secret phrase. Thus a host cannot defeat it merely by disabling the external decoding watermark processor: the learned model itself supplies the signal.

The tested changes include fine-tuning, prompt wrappers, low-precision representations, pruning, input/output paraphrasing and translation. Domain restriction reduces exposure of the watermark in unrelated ordinary traffic. The design addresses two clear weaknesses of fixed fingerprints: easily recognized trigger strings and brittle exact-response matching.

However, its detection result is a multi-query experiment. With 1,000 replies, a very weak residual signal may become detectable even when most individual replies fail. A comparison that reports evasion one reply at a time does not automatically show failure of this original verifier. FSR is averaged over five independent detection trials, so reported perfect success is not a precise estimate of near-perfect population recall.

Preserving benchmark accuracy also does not establish good open-ended generation within the marked domain. [[Language Model Fingerprinting Requires Rethinking Watermark Teachers]] reevaluates that trade-off. The two papers together motivate measuring detection, query cost and legitimate output quality on the same marked model.

## Key numbers

- Three instruction models: Llama3.2-1B, Qwen2.5-3B and Llama3.1-8B (§5).
- 1,000 queries × at most 200 output tokens; five verification repetitions (§5; f1).
- FSR 1.0 across listed full/LoRA fine-tunes (Table 2; f1).
- Domain-only detection in the leakage ablation (Figure 9; f2).

## Methods and limits

- The evaluation of transformations is finite; it does not cover arbitrary watermark-aware unlearning, an independent teacher-to-student extraction, or routing fingerprint-domain requests elsewhere.
- [[Are Robust LLM Fingerprints Adversarially Robust]] attacks an earlier version/configuration with separately scored responses; rerun both verifiers at matched budgets.
- Quality claims should be reconciled with the October 2026 teacher reevaluation rather than inferred from mean task accuracy.
- Whole-domain filtering can carry costs for legitimate users, but those costs depend on the service's actual user population.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
