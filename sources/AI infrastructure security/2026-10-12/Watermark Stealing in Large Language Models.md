---
type: source
kind: paper
title: "Watermark Stealing in Large Language Models"
author: ["Jovanović, Nikola", "Staab, Robin", "Vechev, Martin"]
issued: 2024-02-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.19361"
doi: "10.48550/arXiv.2402.19361"
arxiv: "2402.19361"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM output watermarks, spoofing and removal"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Watermark Stealing in Large Language Models

**Provenance.** ICML 2024 attack work, read in [arXiv v2](https://arxiv.org/html/2402.19361v2), revised 2024-06-24; [project/code](https://watermark-stealing.org/). Found through the ETH watermark-fingerprinting research trail.

**Who is behind it.** ETH Zurich SRI researchers with watermarking/security expertise; authors of later watermark-based fingerprinting work. Original author-run attacks on research watermark schemes; no claim to have attacked a currently deployed vendor watermark was verified.

## Facts

- The main stealing setup uses "30,000" API queries and estimates $42 under January 2024 ChatGPT API prices (§6.1, introduction footnote). As of 2024; original query count and historical price proxy, not measured current cost. ^f1
- Watermark-aware DIPPER yields "KGW2-SelfHash" scrubbing evasion 90%, 79%, 84%, 76%, versus baseline 2%, 0%, 2%, 3%, across the four Table 4 conditions. At expected FPR 10⁻³, perplexity and semantic similarity worsen somewhat. As of v2; original experiments. ^f2

## Views

- Jovanović et al. argue reverse-engineering approximate watermark statistics enables both forgery and better removal, undermining an assumed trade-off between spoofing and scrubbing resistance. They favor more adversarial testing before treating current signals as reliable attribution (§§1, 8). ^v1

## Summary

The adversary obtains watermarked outputs through an API and uses an auxiliary open model to estimate which token choices the watermark favors. The attacker knows the public algorithm and configuration, but not its private key. Main results do not require a detector API or an otherwise identical unmarked model.

Approximate recovery is enough. The attacker can bias an independent model toward the estimated signal and produce text falsely attributed to the victim. The same estimated preferences can be reversed when paraphrasing genuine marked text, helping remove the signal. The study therefore addresses both sides of attribution error.

Its long-text experiments are especially relevant because simple paraphrasing was already known to weaken short outputs. Table 4 shows a substantial improvement over the same paraphraser without stolen watermark information. However, stronger removal is accompanied by changes in external-reference perplexity and semantic similarity; success should be judged at the service's actual quality requirement, rather than detector failure alone.

For a malicious host, this supplies a practical output-laundering mechanism. It does not require erasing the model's weights and can sit between model generation and a verifier. It is also distinct from distillation: the central experiment learns a token-bias estimate and modifies decoding. Later learned or domain-restricted watermarks may change the attack's information requirements, so their security requires matched remeasurement.

## Key numbers

- 30,000 stealing queries; historical $42 proxy (§6.1; f1).
- KGW2-SelfHash scrubbing 76–90% versus ordinary DIPPER 0–3% (Table 4; f2).
- Original scrubbing outputs exceed 1,000 tokens on average, reduced to about 900 after paraphrasing (§6.2).
- Four example spoofing success values for the Mistral attacker are 81%, 81%, 86%, 80% (Table 1).

## Methods and limits

- Assumes known scheme/parameters, sample access and an auxiliary model; it does not recover the secret key exactly.
- Nominal detector FPR describes ordinary unmarked text, not intentionally forged text.
- PPL/semantic metrics are proxies for preserved usefulness; attack success alone is insufficient.
- No guarantee applies to every watermark family or later production implementation.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
