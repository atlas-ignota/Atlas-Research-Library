---
type: "source"
kind: "paper"
title: "Auditor-Assisted Summary-Channel Verification for Hosted LLM Identity Substitution"
author: ["Zhang, Ziyi","Wang, Ziyao","Sun, Guoheng","Li, Ang","Li, Jian"]
issued: "2026-10-19"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.25982"
doi: "10.48550/arXiv.2610.25982"
arxiv: "2610.25982"
original: "https://arxiv.org/html/2610.25982v1"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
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

# Auditor-Assisted Summary-Channel Verification for Hosted LLM Identity Substitution

**Provenance.** Imported from dot escher's SUMMARK - Summary Identity Is Not Answer Provenance.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected v 1 main conceptual/method passages; no full benchmark or proof audit. Import qualifications: Omit all detailed detection/spoofing percentages from draft absent table alignment. Do not describe authenticated invocation as an implemented secure provisioning protocol.

**Who is behind it.** Stony Brook and University of Maryland researchers evaluate their own SumMark statistical watermarking framework. Affiliations checked; funding not checked.

## Facts

- The protocol checks summary-channel consistency; decoupled answer generation needs extra coupling or deployment attestation to establish answer provenance. Exact excerpt: "the guarantee is summary-channel consistency" (Figure 1 caption;§2 threat model / scope). As of 2026-10-19 v 1; Original authors' defined guarantee. ^f1
- The provisioning model assumes authenticated invocation prevents provider extraction of keys, carriers and adapter weights. Exact excerpt: "the provider may use the authorized material during legitimate serving, but cannot extract the secret key" (§2 Setup and threat model, auditor verification material). As of 2026-10-19 v 1; Original assumption, not an implemented enforcement result. ^f2

## Views

- SumMark authors: A keyed summary watermark offers an efficient audit surface for claimed family/scale identity. Reasoning: Offline enrollment and calibrated token statistics can detect selected identity substitutions without runtime logs or internal access. Confidence/limits: Statistical experimental guarantee under provisioning assumptions, not end-to-end provenance. ^v1

## Summary

SumMark moves identity-verification evidence into a user-visible reasoning summary. A trusted auditor enrolls identities, constructs vocabulary carriers and adapters, and calibrates thresholds before deployment. Audit-time decisions use only the claimed identity and released summary. The source expressly limits this to summary consistency if answer and summary pipelines differ. It also assumes authenticated invocation prevents extraction of verification material. These requirements are central to interpreting reported substitution detection; the paper does not by itself certify which model generated every final-answer token.

## Methods and limits

Metadata/licence, abstract, main threat model and guarantee/provisioning passages read. Experimental tables, spoofing numbers and artifacts not independently verified.

## Other versions and related editions

- https://arxiv.org/abs/2610.25982v1
