---
type: source
kind: paper
title: "Preventing Machine Learning Poisoning Attacks Using Authentication and Provenance"
author: ["Stokes, Jack W.", "England, Paul", "Kane, Kevin"]
issued: 2021-11-29
publisher: "MILCOM 2021 - 2021 IEEE Military Communications Conference (MILCOM)"
link: "http://dx.doi.org/10.1109/MILCOM52596.2021.9653139"
doi: "10.1109/milcom52596.2021.9653139"
arxiv: "2105.10051"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Preventing Machine Learning Poisoning Attacks Using Authentication and Provenance

**Provenance.** Primary Microsoft Research provenance-system design, found through searches for poisoning prevention by authentication. Read the eight-page [arXiv v1](https://arxiv.org/abs/2105.10051v1), especially §§III–IV, VII–XI. Both arXiv and conference DOI bibliography lookups succeeded; frontmatter uses the conference record, while scientific claims below concern the May preprint.

**Who is behind it.** All three authors were at Microsoft Research. VAMP extends Microsoft's AMP media-provenance architecture and Azure services. The authors describe their own implementation; this is an engineering proposal, without an independent adaptive poisoning evaluation in the edition read. No separate funding disclosure was identified.

## Facts

- VAMP assumes its hosts, service, manifest database, tools, ledger, trusted execution environment and cryptographic trust infrastructure are secure: "assumed to be secure" (§III). As of May 2021 v1; original threat-model specification. ^f1
- Object authentication checks the signature and hashes against the object's contents: "verifying the creator’s signature" (§IV.A). As of v1; original protocol description, rather than a statistical test of whether the contents teach a harmful behavior. ^f2
- Training uses authenticated components with guarantees that they "have not been altered" (§VII). As of v1; original stated protection relative to the committed artifacts. ^f3
- The authors report C# implementation and "ML.NET test cases" (§XI). As of v1; original implementation disclosure. This section supplies no measured malicious-approved-contributor trial. ^f4

## Views

- Stokes, England and Kane advocate extending authentication across data, software, trained weights and evaluation inputs. Their reasoning is that statistical poisoning detectors can make errors, whereas signatures and hashes can establish object integrity. They do not supply an empirical confidence level for detecting semantic poison submitted by the legitimate signer. ^v1

## Summary

VAMP binds datasets, labels, software and model artifacts to signed manifests, with relationships that can describe transformations and upstream ingredients. A distributed ledger adds publication-order evidence and an audit trail. Verification before training or inference detects alterations relative to the authenticated artifacts. This can close important routes involving substituted datasets, modified dependencies or swapped model files.

Its relevance to an approved-data insider turns on when and by whom the baseline is authenticated. The dataset creator first creates the data and its manifest; the trainer then verifies the manifest and contents. An accurately signed malicious contribution need not violate either check. Nothing in the described signature/hash procedure determines whether the original labels, examples or transformations are benign. This is an inference about the protocol's boundary, not a performed bypass of a deployed VAMP service.

The same distinction applies to execution assurance. Authenticating the training program and its inputs is useful evidence about the intended recipe. It is not an independent replay or proof that all claimed computation actually occurred, and neither property alone proves desirable learned behavior. The paper's implementation section is short and does not report an adaptive attacker challenged by provenance verification, faithful-execution checks and model audits together.

## Key numbers

- Eight PDF pages in the May 2021 preprint; no quantitative adaptive poisoning catch rate reported in the inspected protocol and implementation sections.

## Methods and limits

- Architecture, manifest formats and implementation description; no production frontier-model ingestion experiment or combined audit-stack evaluation.
- Secure computing and trust infrastructure are assumptions. Data-source identity and artifact integrity are not semantic safety claims.

## Versions

- [May 2021 arXiv v1](https://arxiv.org/abs/2105.10051v1): edition read.
- [MILCOM 2021 publication](https://doi.org/10.1109/MILCOM52596.2021.9653139) and [Microsoft publication page](https://www.microsoft.com/en-us/research/publication/preventing-machine-learning-poisoning-attacks-using-authentication-and-provenance/): same work; final-version textual differences were not audited.
