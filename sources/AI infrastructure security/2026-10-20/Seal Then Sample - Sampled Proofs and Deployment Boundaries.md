---
type: "source"
kind: "paper"
title: "Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B"
author: ["Lim, Youki", "Yong, Sam"]
issued: "2026-09-23"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.27367"
original: "https://arxiv.org/html/2609.27367v1"
arxiv: "2609.27367v1"
doi: "10.48550/arXiv.2609.27367"
edition: "v1; registry labels arXiv-issued DOI pending registration"
license: "CC BY 4.0"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B

**Provenance.** Imported from dot escher's `Seal Then Sample - Sampled Proofs and Deployment Boundaries.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** TrueOpen authors Lim and Yong report commercially motivated protocol research funded by their organization; most timing measurements are single observations.

## Facts

- One 70B run sealed 163 chunks and proved five. Its 1,259-second seal/prove time excludes 48,706 seconds generating the integer trace; the per-inference subtotal is 50,011.3 seconds on a 2 TB host. "Seal 163 chunks and prove five" (Section 6.4,Table4). As of 2026-09-23; Original study or audit by the named authors/organization. ^f1

- With two anchors and three sampled candidates among 161, a single fixed invalid candidate is sampled with probability 3/161. The soundness argument remains conditional on encoded relations and authentication/sampling assumptions. "conditional bounds on encoded relations." (Section 3.3). As of 2026-09-23; Original study or audit by the named authors/organization. ^f2

## Views

- Lim and Yong propose sealing before sampling to prevent adapting a trace after the challenge. They explicitly leave authenticated registration and challenge ordering as deployment obligations. Confidence is not quantified in the checked passages. ^v1

## Summary

The prototype commits chunk boundaries before selecting a subset for proof and includes prompt and answer anchors. It evaluates proof packaging, a short-request service simulation and a single larger-model run. The timing breakdown matters: seal/prove cost is only one part of the larger inference pipeline, with integer trace generation dominating the reported 70B example.

Selected proofs concern encoded relations, not unproved transitions or exact native floating-point execution. When only three of 161 candidate chunks are sampled, coverage of a fixed isolated invalid candidate is correspondingly limited. Authenticated model registration, unique commitments and externally ordered challenges also require deployment machinery. An answer changed after proof construction is a different test from fabricating an invalid trace before sealing. These qualifications prevent treating a working proof subset as a general delivered-inference guarantee.

## Methods and limits

Original Table 4 cells and the conditional-bound prose checked; no proof, code or service replication. The manuscript is CC BY; a separate restriction concerns redistribution of its modified backend, not the paper.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2609.27367v1)
- v1; registry labels arXiv-issued DOI pending registration
- [Canonical bibliographic record](https://arxiv.org/abs/2609.27367)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2609.27367v1); reproduction basis: CC BY 4.0.

Seal Then Sample - Sampled Proofs and Deployment Boundaries - Full text
