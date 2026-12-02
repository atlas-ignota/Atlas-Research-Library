---
type: "source"
kind: "paper"
title: "Vulnerabilities in Partial TEE-Shielded LLM Inference with Precomputed Noise"
author: ["Saini, Abhishek", "Jiang, Haolin", "Liu, Hang"]
issued: 2026-02-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.11088"
doi: "10.48550/arXiv.2602.11088"
arxiv: "2602.11088"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Vulnerabilities in Partial TEE-Shielded LLM Inference with Precomputed Noise

## Provenance

Imported from `dot escher 2026-10-15/Partial TEE Inference - Simulated Integrity Failure and Hardware Timing.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Rutgers researchers present their own cryptanalysis: relevant protocol expertise, with an author incentive to emphasize novelty and severity.

## Facts

- Physical SGX/A100 supports selected protocol-performance benchmarks; vulnerability analysis uses “faithful simulations” of TLG/Soter cores, with integrity activations drawn from a “normal distribution” (§6.1). As of 2026-02-11; original source statement. ^c2imp20261015-56-f1

- Figure 8 reports “100%” attack success after sufficient learning; its prose/caption supplies no repetition denominator or uncertainty estimate (§6.4). As of 2026-02-11; original source statement. ^c2imp20261015-56-f2

## Views

Authors describe “total compromise” (§6.7). Weight as a conditional protocol counterexample, not an observed deployed-Soter breach or a general defeat of trusted hardware. ^c2imp20261015-56-v1

## Summary

The work uses hardware for selected performance benchmarks and simulations for its controlled protocol-vulnerability analysis. Those evidence types must remain separate. The reported attack-success threshold follows learning of the simulated noise subspace; it is not a measured fleet compromise rate. The result bears on the assumptions of partial TEE protection, while hardware timing and security under real deployment conditions require their own evidence.

## Key numbers

- Physical SGX/A100 supports selected protocol-performance benchmarks; vulnerability analysis uses “faithful simulations” of TLG/Soter cores, with integrity activations drawn from a “normal distribution” (§6.1). As of 2026-02-11; original source statement.

- Figure 8 reports “100%” attack success after sufficient learning; its prose/caption supplies no repetition denominator or uncertainty estimate (§6.4). As of 2026-02-11; original source statement.

## Methods and limits

The adversary controls everything outside a perfectly secure enclave (§2.3). Target protocols reuse static secret bases; this is not hardware compromise. Adaptive/behavioral defenses are untested (Appendix C.1). HTML main text and discussion read; figure pixels, code and proofs not independently validated. Simulated integrity results must remain distinct from physical performance measurements.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2602.11088v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2602.11088v1. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2602.11088v1". Previous issued field: "2026-02-11". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-260211088v1

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed): weight-usability recovery and attacker budget

**Provenance.** Re-read original https://arxiv.org/html/2602.11088v1 and its PDF, focusing on confidentiality recovery rather than the integrity result already extracted above. Table4/5 row-column alignment visually checked against PDF p.12. No independent implementation or recovery run. The paper's target is a TLG-like adaptation with a reused low-rank precomputed noise basis, not a finding that the original TransLinkGuard fresh-mask implementation necessarily has that basis.

### Facts

- The adversary controls the host/GPU and TEE-GPU traffic but not the perfectly secure enclave (§2.3). Confidentiality recovery requires a running authorized enclave and chosen intermediate activations, rather than only a stolen checkpoint. "zero-vector queries" (§6.2) and canonical-basis queries reveal the reused mask subspace and layer permutation (§4). Original protocol attack as of2026-02-11. ^c1lock20261017-f1
- Table4 budgets are for a "single layer’s secret permutation" (§6.6, PDF p.12). At K=10: LLaMA3-8B, d=14,336,14,346 queries, approximately6.2min; Gemma3-27B, d=21,504,21,514 queries,14.3min; LLaMA3-70B, d=28,672,28,682 queries,25.4min; LLaMA3.1-405B, d=53,248,53,258 queries,100.7min. These are per-layer times from a "single-threaded proof-of-concept implementation", not end-to-end405B recovery or fine-tuning costs. Original; visually checked. As of 2026-02-11. ^c1lock20261017-f2
- The algorithm also describes K+delta calibration queries with a "zero-vector input" (§4.2), whereas Table4 counts d+10 and does not visibly add that slack (§4.2/Table4). Training examples are unnecessary in this chosen-activation algebraic attack. Do not infer a complete whole-model query budget without layer counts and calibration details. Original. As of 2026-02-11. ^c1lock20261017-f3
- Table5's "Attacker-Reconstructed Model" matches the unprotected LLaMA3-8B baseline: GSM8K82.34%,240tok/s, no TEE; the protected system has82.34%,18tok/s and needs a TEE (§6.7, p.12). These are authors' protocol simulation/benchmark results, not an independently observed breach of a deployed protected LLM. Original; visually checked. As of 2026-02-11. ^c1lock20261017-f4
- Vulnerability analysis uses "faithful simulations"; SGXv2 Xeon Silver4309Y and A10080GB hardware support separate performance experiments (§6.1). The SOTER subspace attack targets integrity fingerprints, not confidential-weight reconstruction. Original. As of 2026-02-11. ^c1lock20261017-f5

### Views and limits

- Authors interpret reusable low-dimensional secret structure as incompatible with repeated adversarial access. The result is conditional on static precomputation, activation-query access and the unmodeled behavioral countermeasures noted in AppendixC.1; it does not defeat the enclave hardware. ^c1lock20261017-v1
