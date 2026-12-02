---
type: "source"
kind: "paper"
title: "Artemis: Efficient Commit-and-Prove SNARKs for zkML"
author: ["Lycklama, Hidde","Viand, Alexander","Avramov, Nikolay","Küchler, Nicolas","Hithnawi, Anwar"]
issued: "2024-09-18"
publisher: "arXiv"
link: "https://arxiv.org/abs/2409.12055"
doi: "10.48550/arXiv.2409.12055"
arxiv: "2409.12055"
edition: "v2; first submitted September 18, 2024"
original: "https://arxiv.org/html/2409.12055v2"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Artemis: Efficient Commit-and-Prove SNARKs for zkML

**Provenance.** Imported from dot escher's Artemis - Efficient Commit-and-Prove SNARKs for zkML.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: v2 title/affiliations, introduction, background, design prose, qualitative evaluation and acknowledgements; table-only timings omitted. Import qualifications: Omit draft's table-only model timing ratios and verification figures unless independently checking original table rows/columns.

**Who is behind it.** ETH Zurich, Intel Labs and Toronto-affiliated authors evaluate their construction; acknowledgements state Google gift and NSERC support.

## Facts

- Artemis supports commitments that do not require a trusted setup; KZG and IPA differ. Exact excerpt: "KZG commitments require a trusted setup to generate the public parameters, whereas IPA commitments rely on inner product arguments over elliptic curves and allow for a transparent setup" (II Background, Halo2). As of 2025-06-13; Original author report. ^f1
- The advice/witness commitment precedes verifier challenges. Exact excerpt: "the prover commits to the advice columns containing the witness before receiving the challenges from the verifier." (IV-B Artemis design). As of 2025-06-13; Original protocol description. ^f2

## Views

- Lycklama et al.: Efficiently tie inference proofs to an external model commitment. Reasoning: Unbound inference proofs cannot demonstrate use of a designated model; commit-and-prove adds that linkage. Confidence/limits: Conditional cryptographic construction; endorsement of commitment remains external. ^v1

## Summary

Artemis is a commit-and-prove SNARK designed to bind a proof's model witness to an external commitment. A commitment can be audited or endorsed independently, but that endorsement remains outside the inference proof. The design commits advice columns before receiving verifier challenges and supports homomorphic commitments including IPA, which avoids KZG's trusted setup. The paper evaluates several models and argues low added commitment-verification overhead relative to the base proof. These construction and overhead claims do not authenticate the commitment's issuer, establish floating-point equivalence, or cover traffic outside proved computations.

## Methods and limits

ETH/Intel/Toronto authors evaluate their own construction; Google gift and NSERC support stated in acknowledgements. Earlier-version protocol error acknowledged. No artifacts or replication.

## Other versions and related editions

- https://arxiv.org/abs/2409.12055v2
