---
type: source
kind: paper
title: "AI-Supported Eliminative Argumentation: Practical Experience Generating Defeaters to Increase Confidence in Assurance Cases"
author: ["Viger, Torin", "Murphy, Logan", "Diemert, Simon", "Menghi, Claudio", "Joyce, Jeff", "Di Sandro, Alessio", "Chechik, Marsha"]
issued: 2024-10-28
publisher: "2024 IEEE 35th International Symposium on Software Reliability Engineering (ISSRE)"
link: "http://dx.doi.org/10.1109/ISSRE62328.2024.00035"
doi: "10.1109/issre62328.2024.00035"
license: "https://doi.org/10.15223/policy-029"
tier: 2
bib: verified
accessed: 2026-10-14
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety","AI assistance for assurance cases and hazard analysis"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# AI-Supported Eliminative Argumentation — Defeater Usefulness

**Provenance.** [Author PDF](https://criticalsystemslabs.com/wp-content/uploads/2025/05/AI-Supported-EA-with-copyright.pdf), §IV; bibliography verified with bib.

**Who is behind it.** Assurance researchers working with an industrial partner; three authors evaluated outputs, and "one author was directly involved in creating each AC" (§IV, p.5). Independence is limited.

## Facts

- GPT-4 generated "171 defeaters" across nine fragments (§IV, p.5). Original evaluation, 2024. ^f1
- Developers found 15/44 unique ACC candidates and 18/78 MPS candidates useful (§IV-C, pp.6–7, "useful"). Original, 2024. These denominators count generated suggestions. ^f2
- A discovered timing-bound error was a "typo" (§IV-C, p.7); no deliberate planting is reported. Original, 2024. ^f3

## Views

- Authors argue generated defeaters can reveal useful doubts after human filtering; some output remains redundant or hallucinatory (§V). ^v1

## Summary

The experiment examines candidate-doubt quality, not reviewers' recall against a hidden flaw inventory. Real discoveries show assistance can be useful; they do not reveal missed errors. Although described as nuclear-domain work, MPS protects CERN's particle accelerator, not a power reactor. The ACC case is representative of confidential automotive cases.

## Key numbers

- 171 candidates; useful fractions 15/44 and 18/78 (^f1–f2), not catch rates.

## Methods and limits

Author/developer judgments, selected fragments, no blinded planted-error comparison.
