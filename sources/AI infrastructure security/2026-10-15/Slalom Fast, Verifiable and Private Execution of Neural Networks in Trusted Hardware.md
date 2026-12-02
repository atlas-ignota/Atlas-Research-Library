---
type: "source"
kind: "paper"
title: "Slalom: Fast, Verifiable and Private Execution of Neural Networks in Trusted Hardware"
author: ["Tramèr, Florian", "Boneh, Dan"]
issued: 2018-06-08
publisher: "arXiv"
link: "http://arxiv.org/abs/1806.03287"
doi: "10.48550/arXiv.1806.03287"
arxiv: "1806.03287"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Slalom: Fast, Verifiable and Private Execution of Neural Networks in Trusted Hardware

## Provenance

Imported from `dot escher 2026-10-15/Slalom - Verification and Prototype Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Stanford researchers Tramèr and Boneh evaluate their own cryptographic systems design.

## Facts

- Freivalds checks target "40 bits of statistical soundness per layer" (§4.1); secure randomness, secret state and trusted TEE underlie guarantees (§§3.2–3.3). As of 2019-02-27; original source statement. ^c2imp20261015-75-f1

- Single-threaded SGX/i7-6700 plus TITAN XP delivers 10.7× VGG16 private-and-verified throughput versus enclave-only; encrypted, authenticated factors occupy "untrusted memory" (§§3.3,4.1–4.3). As of 2019-02-27; original source statement. ^c2imp20261015-75-f2

## Views

Authors argue efficient secure inference (§6). Reader assessment: persuasive mechanism evidence, not production assurance. ^c2imp20261015-75-v1

## Summary

Linear layers go to GPU; nonlinearities stay trusted (§2.3). Offline one-use masks, layerwise exchanges and >50MB/VGG16 inference communication remain costs (§§2.3,3.3). Layerwise error accumulates (Appendix B). TEE security is not formally modeled (Appendix A); training remains open (§5). Reported speedups concern online execution.

## Key numbers

- Freivalds checks target "40 bits of statistical soundness per layer" (§4.1); secure randomness, secret state and trusted TEE underlie guarantees (§§3.2–3.3). As of 2019-02-27; original source statement.

- Single-threaded SGX/i7-6700 plus TITAN XP delivers 10.7× VGG16 private-and-verified throughput versus enclave-only; encrypted, authenticated factors occupy "untrusted memory" (§§3.3,4.1–4.3). As of 2019-02-27; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/1806.03287v2

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 1806.03287. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/1806.03287v2". Previous issued field: "2019-02-27". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-180603287
