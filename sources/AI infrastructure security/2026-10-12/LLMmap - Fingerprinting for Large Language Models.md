---
type: source
kind: paper
title: "LLMmap: Fingerprinting For Large Language Models"
author: ["Pasquini, Dario", "Kornaropoulos, Evgenios M.", "Ateniese, Giuseppe"]
issued: 2024-07-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2407.15847"
doi: "10.48550/arXiv.2407.15847"
arxiv: "2407.15847"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
bib-checked: 2026-10-13
csl-type: preprint
---

# LLMmap: Fingerprinting for Large Language Models

**Provenance.** USENIX Security 2025 paper, pp. 299–318; first preprint 2024-07-22, [v4](https://arxiv.org/html/2407.15847v4) revised 2025-02-10. Read the proceedings record, v4 methods/results and fine-tuning appendix. [Code](https://github.com/pasquini-dario/LLMmap) belongs to this work.

**Who is behind it.** Dario Pasquini at RSAC Labs, with work begun at George Mason; Kornaropoulos and Ateniese at George Mason. NSF support is acknowledged. The framing is security reconnaissance, with the fingerprinter treated as an attacker seeking model-specific vulnerabilities.

## Facts

- The published abstract reports "42 different LLM versions with over 95% accuracy" with as few as eight interactions. The open-set held-out-model test, after adding that model's reference signature, achieves "81.2% accuracy" (§7.2.2). As of v4; original experiments. ^f1
- Blocking or replacing two recognizable response classes "reduces the fingerprint accuracy by more than 50%" (§8.1). Alternative query families recover performance; 30 random Alpaca prompts reach about 90% classification accuracy (§8.2/Figure 8). As of v4; original measurements. ^f2

## Views

- Pasquini et al. expect complete behavioral concealment to be difficult without changing useful functionality. Their reasoning is that discriminative information also appears in generic legitimate prompts, not just conspicuous model-name or refusal queries (§8). This is an interpretation of finite experiments, not an impossibility proof. ^v1

## Summary

LLMmap sends selected queries to an application and classifies response traces. It is designed to tolerate unknown system prompts, decoding configurations and application wrappers such as retrieval and chain-of-thought. It requires no implanted watermark and can characterize proprietary models through their outputs.

Its two modes should be distinguished. Closed-set classification chooses among known training labels. The open-set representation can accept new model signatures into its reference database. Testing a held-out model after adding its signature produces lower accuracy than the headline closed-set result. Recognizing an unseen model without any signature is another experiment, rather than a promise of successful ancestry attribution.

The malicious-host experiment also has two sides. Recognizing particular response classes and changing those replies weakens the default probe set. A fingerprinter that adapts its queries can regain discrimination, and generic prompts contain useful evidence at greater query cost. This means cheap static filtering is not a demonstrated universal evasion strategy, while the unmodified headline accuracy is also not a malicious-host result.

Appendix C studies five Llama-3.1-8B-Instruct derivatives. Specialized medical fine-tuning changes self-description and refusal wording, making its signature diverge most; removing alignment changes a narrower behavior set. The appendix measures signature distance, not a calibrated probability that every fine-tuned descendant will be detected. It explicitly anticipates that heavy refinement can break association.

## Key numbers

- 42 versions, eight interactions, over 95% closed-set accuracy (abstract; f1).
- 81.2% held-out-model identification with a reference signature (§7.2.2; f1).
- About 90% accuracy with 30 random prompts (§8.2; f2).
- Five derivatives and averaging over 25 prompt configurations (Appendix C).

## Methods and limits

- The reachable application is modeled as a stateless output oracle; arbitrary routing, output laundering and deployment changes need separate tests.
- No independent distillation lineage experiment or passive encrypted-network detector is supplied.
- The mlprints paper does not experimentally defeat this classifier. Its general description of classifiers as closed-set misses LLMmap's extension.
- Version identification and derivative association are different metrics; neither establishes operator identity.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
