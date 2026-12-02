---
type: "source"
kind: "paper"
title: "Holding Secrets Accountable: Auditing Privacy-Preserving Machine Learning"
author: ["Lycklama, Hidde","Viand, Alexander","Küchler, Nicolas","Knabenhans, Christian","Hithnawi, Anwar"]
issued: "2024-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/lycklama"
arxiv: "2402.15780"
original: "https://www.usenix.org/system/files/usenixsecurity24-lycklama.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Holding Secrets Accountable: Auditing Privacy-Preserving Machine Learning

**Provenance.** Imported from dot escher's Holding Secrets Accountable - Auditing Privacy-Preserving Machine Learning.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. The helper verifies the February 24, 2024 arXiv preprint; the inspected source is the August 2024 USENIX proceedings edition. Its edition-specific date/publisher/byline are retained with bib: page and the preprint is listed as another version. Import qualifications: Delete the draft’s degree-0 polynomial specification/proof critique: this reader did not establish or independently validate it. Preserve explicit protocol and security assumptions only.

**Who is behind it.** ETH Zurich, Intel Labs and EPFL authors propose and evaluate Arc. Byline affiliations checked; funding and independent review not checked.

## Facts

- Arc assumes at least one honest input/output participant, and at least one honest computing party in each secure-computation phase; particular MPCinstantiations may impose stronger thresholds. Exact excerpt: "We assume that at least one party that provides inputs" (Section 3, adversary model). As of USENIXSecurity 2024; Original author report or experiment; not independently replicated. ^f1
- A client identifies the requested model commitment in the inference protocol; mismatching commitments cause abort. Exact excerpt: "identifying the requested model" (Figure 3, inference stepI.1; Section 3.2). As of USENIXSecurity 2024; Original author report or experiment; not independently replicated. ^f2
- Auditing requires traditional identifiable abort rather than public identification; training/inference require only security with abort. Exact excerpt: "we therefore only require traditional ID-Abort" (Section 3.1, Modeling Cryptographic Auditing). As of USENIXSecurity 2024; Original author report or experiment; not independently replicated. ^f3

## Views

- Lycklama and colleagues: Cryptographic consistency can support privacy-preserving post-hoc audits across training, inference and auditing. Reasoning: Commitments and signed/computation-proof receipts bind declared inputs and model; auditing still depends on the selected function and honest-party thresholds. Confidence/limits: Not quantified. ^v1

## Summary

Arc links training, inference and later privacy-preserving audits through commitments and receipts. Its inference protocol lets clients identify the intended model commitment and abort on mismatch. Security assumes honest participants and, where secure computation is used, an honest computational party, with potentially stronger requirements for particular MPCprotocols. The audit phase requires identifiable abort but not public identification or guaranteed completion. This provides a conditional framework for checking requested computations while preserving privacy; it does not establish benign data, general behavioral safety, or independence from the setup and participation assumptions.

## Methods and limits

Selected Section 3 adversary model, Section 3.1, Figure 3 textual protocol steps and local-robustness paragraph read; no code, proof artifacts, benchmarks, setup or deployment test.

## Other versions and related editions

- https://arxiv.org/abs/2402.15780v2
