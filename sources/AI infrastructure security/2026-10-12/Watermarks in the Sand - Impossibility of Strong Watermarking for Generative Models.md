---
type: source
kind: paper
title: "Watermarks in the Sand: Impossibility of Strong Watermarking for Generative Models"
author: ["Zhang, Hanlin", "Edelman, Benjamin L.", "Francati, Danilo", "Venturi, Daniele", "Ateniese, Giuseppe", "Barak, Boaz"]
issued: 2023-11-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2311.04378"
doi: "10.48550/arXiv.2311.04378"
arxiv: "2311.04378"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM output watermarks, spoofing and removal"]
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

# Watermarks in the Sand: Impossibility of Strong Watermarking for Generative Models

**Provenance.** ICML 2024 work, read in [arXiv v5](https://arxiv.org/html/2311.04378v5), revised 2025-05-27, focusing on theorem assumptions and experimental interpretation. Found through subsequent criticism in Sandcastles in the Storm.

**Who is behind it.** Harvard, George Mason and Sapienza researchers in learning theory and cryptography. The authors both prove a conditional result and instantiate their proposed attack; empirical quality assessment is not independent.

## Facts

- The formal analysis gives the attacker an "exact quality oracle" (§3) and requires a perturbation-induced efficiently mixing walk over acceptable outputs (§4.1.1). As of v5; original theorem assumptions, not measured properties of every real language task. ^f1
- The paper instantiates attacks against three watermark schemes and reports quality metrics on "successfully attacked" examples (Table 1). As of v5; original experiments. These averages are conditioned on success, not averages over all attempted removals. ^f2

## Views

- Zhang et al. conclude strong output watermarking is impossible under their specified quality and perturbation assumptions, and expect those assumptions to become easier to satisfy with more capable models. They argue that weaker-model quality checking and perturbation can suffice (§§1, 4); the empirical universality of the assumptions is not proved. ^v1

## Summary

The formal target is a watermark embedded in generated outputs that a computationally bounded attacker cannot remove without substantially degrading quality. The proposed attacker repeatedly perturbs a marked response, accepts only satisfactory candidates and eventually mixes away dependence on its initial state. The private watermark key and even the watermark scheme need not be known.

The result has genuine force within its assumptions. Keeping the detector secret is not sufficient if an attacker can reliably judge acceptable quality and traverse the acceptable-output space efficiently. Those are substantive capabilities rather than bookkeeping conditions.

Applying the theorem to an operational service therefore requires evaluating both assumptions. A quality oracle must detect accumulated factual, semantic and task errors, not merely rank smooth prose. Mixing must happen within a practical latency and computation budget. The paper also presents experiments, but success-conditioned quality averages do not establish performance on every attempted attack or every task.

[[Sandcastles in the Storm - Revisiting the Impossibility of Strong Watermarking]] investigates these assumptions empirically and reports substantial quality failures and finite-budget barriers. The two works should be read together. A conditional theorem is not invalidated by an imperfect particular attack, while a theorem assuming ideal oracles also cannot replace a measurement of realistic removal cost.

The argument concerns output-watermark persistence. It is not an impossibility theorem for weight ancestry, all behavioral fingerprinting, cryptographic execution proofs or locating a deployment.

## Key numbers

- Two central oracle/mixing assumptions (§4.1; f1).
- Three watermark schemes in the attack instantiation (Table 1; f2).

## Methods and limits

- Exact quality access and sufficient mixing are assumptions; practical approximations may introduce degradation or large cost.
- Experimental quality averages are conditioned on successfully attacked examples.
- Do not translate the theorem into a blanket assertion that all watermarking or lineage attribution is impossible.
- No independently distilled model, fine-tuning retention or malicious serving protocol is identified by the theorem.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
