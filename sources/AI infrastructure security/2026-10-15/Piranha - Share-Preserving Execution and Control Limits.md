---
type: "source"
kind: "paper"
title: "Piranha: A GPU Platform for Secure Computation"
author: ["Watson, Jean-Luc","Wagh, Sameer","Popa, Raluca Ada"]
issued: "2022-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/sec22-watson.pdf"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
edition: "Final USENIX Security 2022 proceedings, pp. 827–844"
reviewed-url: "https://www.usenix.org/system/files/sec22-watson.pdf"
---

# Piranha: A GPU Platform for Secure Computation

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Final proceedings; focused reading, not artifact validation. Replication semantics cross-checked in [Fantastic Four §2.1](https://www.usenix.org/system/files/sec21-dalskov.pdf), not implementation-tested.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.usenix.org/system/files/sec22-watson.pdf>), [original](<https://eprint.iacr.org/2022/892.pdf>), [original](<https://www.usenix.org/system/files/sec22-watson.pdf?download=1>).

## Who is behind it
Berkeley system developers; public grants and corporate gifts.

## Facts
- GPU computation uses shared parameters across separate trust domains and three "semi-honest protocols" (§§2,4.4–5.1). As of 2026-10-15 reading; original source account. ^c2i1209-39-f1
- P-Falcon VGG16/CIFAR10 completes "10 epochs" with batches of 128 in 1,979.92 minutes: 17,235.35 GB per-party communication; 54.26% test accuracy (§6.3, Table 2). The caption instead says iterations. As of 2026-10-15 reading; original source account. ^c2i1209-39-f2
- At 60 ms WAN latency, computation occupies at most "6%" of runtime; observed GPU LAN latency is approximately 1.5 ms (§6.5). As of 2026-10-15 reading; original source account. ^c2i1209-39-f3

## Methods and limits
Online timings exclude preprocessing. These 2/3/4-party schemes protect against one passive corruption. No malicious implementation, stop-latency or refusal trial.

## Views
Authors advocate practical private training (§8). Implemented share-preserving execution is substantive; neither privacy nor benchmark speed establishes shutdown control. ^c2i1209-39-v1

## Summary

Piranha supplies GPU primitives and protocol abstractions for computing on secret shares rather than concentrating plaintext inputs in one participant. Its three evaluated protocols provide semi-honest security and can train VGG16, although training takes roughly 33 hours and communication dominates WAN execution. This is an implemented privacy-computation capability, with major cost and threat-model boundaries. It does not test maliciously deviating participants, emergency shutdown, or the enforceability of a participant’s refusal.

## Key numbers

- VGG16 P-Falcon: 1,979.92 min; 17,235.35 GB per party; 54.26% test accuracy (Table 2).
- 10 epochs with 128-image batches (§6.3); caption says iterations.
- WAN latency 60 ms and compute share at most 6%; LAN latency about 1.5 ms (§6.5).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §2, Threat model, p. 829 and §6.3, Table 2, p. 837. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Omitted the uninspected plaintext-accuracy comparison and detailed FantasticFour reconstruction-threshold claim. The Table 2 epochs/iterations discrepancy remains explicit. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

