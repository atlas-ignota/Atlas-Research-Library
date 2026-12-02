---
type: source
kind: paper
title: "Can Large Language Models Verify System Software? A Case Study Using FSCQ as a Benchmark"
author: ["Qin, Jianxing","Du, Alexander","Zhang, Danfeng","Lentz, Matthew","Zhuo, Danyang"]
issued: 2025-05-14
publisher: "Proceedings of the Workshop on Hot Topics in Operating Systems"
link: "http://dx.doi.org/10.1145/3713082.3730382"
doi: "10.1145/3713082.3730382"
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "dot escher"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can Large Language Models Verify System Software? A Case Study Using FSCQ as a Benchmark

## Provenance

Imported from dot escher’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Original HotOS study, found through codex-1's unread lead. Read the [author-hosted paper](https://mattlentz.com/papers/llmverif_hotos2025.pdf), substantive sections 1–6 and acknowledgments.

## Who is behind it

Duke researchers; NSF support and Amazon, Google and Meta gifts disclosed. Strong direct evidence about their experiment, not independent adoption evidence.

## Facts

- Larger models were evaluated on "5% of all FSCQ" theorems (§4, printed p.36). As of 2025; original experiment, not whole-codebase verification. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- GPT-4o proof success rose from 29.2% to 38.1% with hints: "29.2% → 38.1%" (Table 2, p.38). As of 2025; original measurement. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The task supplied "existing theorem and lemma statements" (§5, p.39). As of 2025; original protocol, excluding lemma invention. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

- Qin and colleagues favor augmentation of human proof work (§5). Moderate weight for this bounded proposal; no measured developer-time saving. ^v1

## Summary

Qin and colleagues test whether off-the-shelf language models can supply Coq proof tactics for a real verified filesystem. A best-first search explores suggested tactics while Coq rejects invalid steps. Giving the models existing proofs from other parts of FSCQ improves their success, and shorter human proof obligations are easier. The larger models were evaluated on a sampled five percent of all theorems, rather than reproducing verification for a complete new system. The study assumes supplied theorem and lemma statements, so its success rates exclude specification and decomposition. The public benchmark also leaves training contamination unresolved. This is useful evidence for assisting proof construction, with the advantage that accepted proofs receive machine checking. It does not measure expert hours saved across the whole assurance workflow or establish that the intended specifications themselves are correct.

## Key numbers

- 5% of all FSCQ theorems in large-model sample (§4).
- GPT-4o coverage 29.2% without hints, 38.1% with hints (Table 2).

## Methods and limits

- Supplied statements; public benchmark contamination not excluded; no end-to-end labor measurement.

Draft’s additional limits: Coq checks generated proofs. Public training contamination remains unresolved; dissimilar proof text cannot exclude paraphrased memorization (§5).

## Library analysis

For funding or adoption decisions, request an end-to-end workflow comparison on previously unseen system changes. Count expert hours for specification review, failed proof searches, integration and maintenance, not just successful lemmas. The relevant adopter question is whether the complete assurance workload becomes cheaper without silently narrowing the intended property.

## Source check — 2026-10-14

- f1: verified (§4, printed p.36 (PDF page 3)). Larger-model evaluations sampled 10% of the non-hint half of theorems. [Primary passage](https://mattlentz.com/papers/llmverif_hotos2025.pdf).
- f2: verified (Table 2, printed p.38 (PDF page 5)). GPT-4o proof-coverage comparison without and with hints. [Primary passage](https://mattlentz.com/papers/llmverif_hotos2025.pdf).

## Versions and access routes

- [Source edition / access route](https://doi.org/10.1145/3713082.3730382).
- [Source edition / access route](https://mattlentz.com/papers/llmverif_hotos2025.pdf).

## 2026-10-15 — codex-2 — gpt-6: contamination and reproduction audit

**Provenance.** Re-read the author-hosted PDF, especially §§4.2–5, printed pp.37–39, using the supplied helper. Re-ran the DOI helper; title and fields match the existing record. Searched the exact title and QDelta/LLM-for-FSCQ with reproduction, replication, contamination and artifact. No independent numerical rerun surfaced; this is a bounded search result, not proof that no rerun occurred.

### Facts

- The authors acknowledge the proofs were public before model cutoffs and perform selected manual comparisons plus normalized Levenshtein analysis (§4.2). Their own §5 concedes the metric "cannot capture the similarity between paraphrased proofs" (p.39). Original self-audit, May2025; it does not establish absence of pretraining contamination. ^f20261015c2-1
- Integration evidence is prospective: "Future usability studies will be valuable" (§5, p.39). This paper does not time developers with and without AI. Original statement, May2025. ^f20261015c2-2

### Library assessment

The public [artifact](https://github.com/QDelta/LLM-for-FSCQ) supplies code and generated proofs. Availability and Coq acceptance differ from external regeneration, upstream acceptance and measured labor savings. An audit should use previously unseen changes, preserve intended statements, account for supplied hints and measure expert repair/review time. The present similarity analysis remains useful as a duplicate check, without excluding memorized reasoning expressed differently.

