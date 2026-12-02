---
type: source
kind: paper
title: "How do practitioners gain confidence in assurance cases?"
author: ["Diemert, Simon", "Shortt, Caleb", "Weber, Jens H."]
issued: 2025-09
publisher: "Information and Software Technology"
link: "http://dx.doi.org/10.1016/j.infsof.2025.107767"
doi: "10.1016/j.infsof.2025.107767"
arxiv: "2411.03657"
accessed: 2026-10-14
tier: 1
areas: ["AI security and control"]
topics: ["AI assistance for assurance cases and hazard analysis"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
csl-type: journal-article
oa-url: "https://doi.org/10.1016/j.infsof.2025.107767"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# How do practitioners gain confidence in assurance cases

**Provenance.** Read [2024 preprint](https://arxiv.org/html/2411.03657v1), §§3–4,6–7; publisher's 2025 abstract/record confirms journal version. One work.

**Who is behind it.** University of Victoria computing researchers; practitioner network supplies sample.

## Facts

- "Every participant" reported peer/independent review (§4.3.4). As of preprint; original interviews, 19 respondents. ^f1
- "only two participants" reported quantitative assessment on real systems (§4.3.4). As of preprint; original self-report. ^f2

## Views

- Authors recommend accessible procedures and validation of repeatability, usefulness and effort before expanding confidence methods (§6.2); participants favored qualitative review/challenge. ^v1

## Summary

Review, defeaters and checklists dominate this sample. Quantitative assessments face distrust of inputs and interpretation. Practitioners describe difficulty deciding when defeater discovery is complete and whether resolved objections should remain visible.

## Key numbers

- Review: 19/19; quantitative methods used: 2/19 (§4.3.4, ^f1–f2).
- Three participants had nuclear-case experience; three medical-device-case experience (Table 2).

## Methods and limits

Structured interviews, open coding; convenience sample, self-report, overlapping industry experience. Not population adoption rates or causal safety effects.

## Seeded-flaw question — 2026-10-14 reading

- Five participants described systematic reasoning-step review, coded separately as "interrogation" (§4.3.4, 2024 preprint). Original interview self-report, not an observed flaw-detection trial. ^f3
- P02 recalled "25 problems" previously unseen and about 12 difficult to fix (§4.3.4, Method: Defeaters). Original anonymized participant recollection; no planted-error inventory or externally verified denominator. ^f4

This study supports distinguishing ordinary review from reasoning scrutiny. The 19/19 adoption result and P02's discoveries cannot establish sensitivity of independent review to seeded errors.
