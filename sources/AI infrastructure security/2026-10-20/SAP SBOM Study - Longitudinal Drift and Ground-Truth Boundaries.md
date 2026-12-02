---
type: "source"
kind: "paper"
title: "A Large Scale Empirical Analysis on the Adherence Gap between Standards and Tools in SBOM"
author: ["Wang, Chengjie", "Wu, Jingzheng", "Lyu, Hao", "Ling, Xiang", "Luo, Tianyue", "Wu, Yanjun", "Zhao, Chen"]
issued: "2026-01-09"
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.05622"
original: "https://arxiv.org/html/2601.05622v1"
arxiv: "2601.05622v1"
doi: "10.1145/3788692"
related-doi: "10.1145/3788692"
edition: "v1; accepted manuscript, not a separately checked publisher edition"
license: "CC BY 4.0"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Large Scale Empirical Analysis on the Adherence Gap between Standards and Tools in SBOM

**Provenance.** Imported from dot escher's `SAP SBOM Study - Longitudinal Drift and Ground-Truth Boundaries.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Chinese Academy of Sciences and University of Chinese Academy of Sciences researchers evaluate their own normalization and assessment framework.

## Facts

- The study compares six SBOM tools' October 2024 and October 2025 versions on the same 3,287 C/C++, Java and Python repositories. "six advanced SBOM tools at October 2024" (Introduction andAppendixA). As of 2026-01-09; Original study or audit by the named authors/organization. ^f1

- The accuracy reference is narrower: 100 randomly selected Python repositories under 10 MB with 660 dependent packages, checked by two authors using metadata, imports and registry evidence. "100 randomly selected Python repositories under 10MB" (Section 4.3). As of 2026-01-09; Original study or audit by the named authors/organization. ^f2

## Views

- Wang and colleagues argue that continuing compliance gaps and regressions warrant tool-specific validation. Agreement among tools is treated separately from accuracy against a curated reference. Confidence is not quantified in the checked passages. ^v1

## Summary

The authors normalize SBOM outputs and evaluate standard compliance, cross-tool consistency and accuracy. A longitudinal stage reruns the same repositories with newer versions, allowing persistent gaps and regressions to be distinguished from changes in the software sample. The broad collection spans three programming-language ecosystems.

The accuracy study uses a much smaller Python-only reference, so it cannot establish equivalent ground truth for the entire collection. Reference construction relies on author checks of project and registry evidence; version scoring has a special rule when reference versions are absent. Binary and image inventories are outside the collection. These distinctions make the study valuable for assessing inventory drift and declared metadata, without treating cross-tool agreement or standards compliance as a verified deployed-build inventory or a closed remediation loop.

## Methods and limits

Two original prose groups checked, plus selected HTML table cells. No repository builds or tool runs replicated. The related TOSEM DOI identifies the same work; its publisher edition was not body-compared.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2601.05622v1)
- v1; accepted manuscript, not a separately checked publisher edition
- [Canonical bibliographic record](https://arxiv.org/abs/2601.05622)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2601.05622v1); reproduction basis: CC BY 4.0.

SAP SBOM Study - Longitudinal Drift and Ground-Truth Boundaries - Full text
