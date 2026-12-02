---
type: source
kind: "paper"
title: "Formally Validating a Practical Verification Condition Generator"
author: ["Parthasarathy, Gaurav","Müller, Peter","Summers, Alexander J."]
issued: "2021"
publisher: "Lecture Notes in Computer Science"
link: "https://doi.org/10.1007/978-3-030-81688-9_33"
doi: "10.1007/978-3-030-81688-9_33"
arxiv: "2105.14381"
license: "CC BY 4.0 (published chapter); arXiv extended version has nonexclusive distribution licence"
tier: 1
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Formally Validating a Practical Verification Condition Generator

## Provenance
Read the [arXiv extended version](https://arxiv.org/abs/2105.14381), especially §§1–3,7,9; conference and extended version kept together. DOI verified. The published CC-BY PDF download returned a bot-check page; the downloaded extended preprint has a different licence. Full text wanted for the licensed published edition.

## Who is behind it
ETH Zurich and University of British Columbia verification researchers presenting their own prototype.

## Facts
- Certificates prove that the generated VC's validity implies correctness of Boogie's input representation: "orthogonal concern" (§1, p.2). Original design, 2021. ^f1
- Supported phases are loop elimination, passification and final VC generation, including type erasure (§1, p.2: "three key phases"). Original implementation, 2021. ^f2
- Evaluation uses "100 programs" from the test suite plus ten algorithmic examples (§7, pp.19–20). Original experiment, 2021. ^f3

## Views
- Parthasarathy et al. argue for per-run certificates instead of verifying an evolving verifier wholesale (§1); no quantified residual-risk estimate. ^v1

## Summary
An Isabelle-checked certificate can remove trust in selected Boogie transformations. It does not validate Dafny-to-Boogie translation, SMT discharge, or executable compilation.

## Key numbers
- Three phases; 100 suite programs; ten examples (§§1,7).

## Methods and limits
Boogie subset/default options. Maps, bitvectors, and early call-desugaring remain outside the demonstrated guarantee (§§2–3,9). Benchmarks sometimes manually desugared.
