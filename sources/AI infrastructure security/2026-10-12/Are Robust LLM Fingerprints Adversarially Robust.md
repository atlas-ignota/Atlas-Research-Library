---
type: source
kind: paper
title: "Are Robust LLM Fingerprints Adversarially Robust?"
author: ["Nasery, Anshul", "Contente, Edoardo", "Kaz, Alkin", "Viswanath, Pramod", "Oh, Sewoong"]
issued: 2025-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.26598"
doi: "10.48550/arXiv.2509.26598"
arxiv: "2509.26598"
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

# Are Robust LLM Fingerprints Adversarially Robust?

**Provenance.** Read [v1](https://arxiv.org/html/2509.26598v1), its PDF and the [mlprints repository](https://github.com/sentient-agi/mlprints). The repository is the implementation of this work, not independent evidence.

**Who is behind it.** University of Washington, Princeton and Sentient researchers studying model ownership. NSF support is acknowledged. Sentient develops fingerprinting infrastructure; the study critiques methods in that same ecosystem. Results are author-run experiments, not an independent reproduction.

## Facts

- Table 1 reports attack success of 100% for eight schemes, 94% for EditMF and 65% for domain-specific watermarking; the relevant label is "ASR (%)" (Table 1). As of v1, 2025-09-30; original measurements. ASR means a fingerprint query fails verification, not that every deployment escapes an investigation. ^f1
- On earlier RoFL, perplexity filtering reaches "100% ASR with no utility drop" (Figure 13; §9.2.2). Original experiments use 128 fingerprints on Llama-3.2-1B-Instruct and Qwen2.5-7B-Instruct. As of v1. ^f2
- Domain-watermark scrubbing achieves "65% ASR" (§9.3.1). The prose reports 92% relative utility while Figure 15 says 90%. This scores 100 healthcare queries individually, with 200-token outputs and a 0.01 detection threshold. As of v1; original measurements. ^f3

## Views

- Nasery et al. argue fingerprint robustness should be designed and evaluated against adaptive malicious hosts, because benign fine-tuning tests omit output suppression, abnormal-confidence detection, unnatural-input filtering and learned watermark-statistic suppression. Empirical confidence is limited to their tested schemes and configurations (§§4–10). ^v1

## Summary

The paper models a host with the marked weights, knowledge of the public scheme, and freedom to alter inference and weights, but without the secret fingerprint randomness. It restricts the host from substituting a different model of equivalent quality. Thus successful attacks do not require wholesale replacement of the useful model. Utility is mean accuracy relative to the baseline on IFEval, GSM8K, GPQA-Diamond and TriviaQA.

The experiments show why persistence and evasion resistance differ. Memorized trigger responses can survive training yet be recognized through high confidence or prevented from appearing by changing a few tokens. Optimization-generated prompts can preserve characteristic responses across related models yet be refused because their likelihood is abnormal. Learned statistical signals can be estimated and suppressed during generation.

The strongest broad lesson is empirical vulnerability of the tested implementations, rather than a theorem excluding future fingerprinting. The abstract's language about complete bypass is stronger than the domain-watermark experiment: 65% of separately scored replies fail, and the authors explicitly acknowledge that a verifier can aggregate more queries. That comparison should be rerun with the original aggregate verification budget.

Version matching also matters. The RoFL attack predates the July 2026 RAFP revision's perplexity-aware defense; this study does not test that revision. Behavioral classifiers such as LLMmap and weight-access methods such as HuRef also lie outside its attacked set.

## Key numbers

- Eight 100% ASRs, EditMF 94%, domain watermark 65%: Table 1; f1.
- RoFL attack uses 128 fingerprint pairs: §9.2.2; f2.
- Statistical attack uses 100 queries × 200 output tokens, evaluated separately: §9.3.1; f3.
- Utility discrepancy, 90% caption versus 92% prose: Figure 15/§9.3.1; f3.

## Methods and limits

- ASR denominators, verification matching rules and utility curves vary by scheme; do not treat the table as a single matched benchmark.
- The statistical attack's per-query threshold differs from the 1,000-query aggregate detection in [[LLM Fingerprinting via Semantically Conditioned Watermarks]].
- Current mlprints lists eight registered fingerprint implementations, although the paper studies ten schemes. Repository inventory is not the paper's experimental inventory.
- [[RAFP - Identifying LLM Lineages via Rare-Region Fingerprints]] records the newer defense. No matched adaptive attack on that revision was found.
- No deployed rogue-model network detector, operational false-positive rate or time to verified shutdown is measured.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
