---
type: "source"
kind: "paper"
title: "NiyamAI - An Intent-Bound AI Agent with Cryptographically Verifiable Guardrails using Zero-Knowledge Proofs"
author: ["Katkar, Aditya","Karkele, Om","Mandhane, Kartik","More, Manisha","Kashid, Yash"]
issued: "2026-08-07"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.07167"
arxiv: "2608.07167"
tier: 2
bib: "page"
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NiyamAI - Cryptographically Verifiable Guardrails for Autonomous LLM Agents

**Provenance.** August 27 v2 PDF read, focusing on §§4.1,4.4 and Table III, plus revision inconsistencies identified by the parallel reader. Bib helper failed with HTTP 429; bibliographic/retraction checks remain pending.

**Who is behind it.** Vishwakarma Institute of Technology, Pune authors evaluate their own prototype; no production adopter is established.

## Facts

- The proved judge is an 11→8→2 network using handcrafted features: "The same model performs classification" (§4.1, pp.7–8). As of 2026-08-27; original design, differing from v1. ^f1
- Table III, p.9, reports proving 1,694.5±92.0 ms, verification 50.7±7.5 ms and an 18.64 KB proof over 30 CPU cycles, under "CRYPTOGRAPHIC PROOF PERFORMANCE RESULTS". Same date; original measurements, provisional due to reporting inconsistencies. ^f2
- Its reference string is generated locally for "testing purposes" (§4.4, p.9). Same date; original setup limitation. ^f3
- Table III's reported median 1,722.04 ms exceeds its p95 1,688.96 ms ("Proof generation, median"/"Proof generation, p95"). Same date; original contradictory table, not a corrected benchmark. ^f4

## Views

- The authors propose proving small judges instead of full LLM reasoning (§4.4); timing precision is explicitly qualified. ^v1

## Summary

The contribution is a small proof boundary. The measured network is much smaller than a language-model safety classifier, and the input is an engineered representation rather than the original conversation.

This reader would ask three questions before using the result in a deployment decision. Does independently checked evidence bind the features to the actual request? Does the circuit include the entire advertised policy evaluation? Can the tool or response be released through any route that skips the proof gate? A correct computation over attacker-chosen features would answer none of these questions.

The v2 result is worth retaining as a lead with provisional cost numbers. An independently reproducible artifact and correction of the timing table would be necessary before treating it as acceptance evidence. Comparative classifier performance is also sensitive to the trained-judge versus zero-shot-baseline asymmetry (§4.5).

## Key numbers

- Proving/verification/proof size: f2; 431 circuit rows, i7-1360P, 16 GB RAM (§4.4).
- No dollar-cost figure or adopter count supplied.

## Methods and limits

Thirty local timing cycles. The parallel reader found stale separate-classifier language in §3.9. No production deployment established.

## Versions

Same arXiv work: first submitted 2026-08-07, revised 2026-08-27. The landing-page title is "NiyamAI - An Intent-Bound AI Agent with Cryptographically Verifiable Guardrails using Zero-Knowledge Proofs"; the read v2 PDF has the shorter title used above. Keep both versions here. Cached v1 descriptions and approximately 2.26-second timings are superseded by the v2 architecture and provisional table.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2608.07167) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.
