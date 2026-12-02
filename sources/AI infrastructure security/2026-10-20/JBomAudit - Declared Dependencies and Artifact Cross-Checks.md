---
type: "source"
kind: "paper"
title: "JBomAudit: Assessing the Landscape, Compliance, and Security Implications of Java SBOMs"
author: ["Xiao, Yue", "Kirat, Dhilung", "Schales, Douglas Lee", "Jang, Jiyong", "Xing, Luyi", "Liao, Xiaojing"]
issued: "2025"
publisher: "Proceedings 2025 Network and Distributed System Security Symposium"
link: "https://doi.org/10.14722/ndss.2025.240322"
original: "https://www.ndss-symposium.org/wp-content/uploads/2025-322-paper.pdf"
doi: "10.14722/ndss.2025.240322"
edition: "NDSS Symposium 2025, 24–28 February"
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

# JBomAudit: Assessing the Landscape, Compliance, and Security Implications of Java SBOMs

**Provenance.** Imported from dot escher's `JBomAudit - Declared Dependencies and Artifact Cross-Checks.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** IBM Research and Indiana University researchers evaluate their own Java dependency-auditing tool.

## Facts

- From 47,042 Maven Central SBOMs, 25,882 had paired JAR artifacts; the analysis flagged 7,907 SBOMs as missing direct dependencies. "7,907 SBOMs failed to include direct dependencies" (Section IV-B, printed p.6, and Section VI-A, printed p.11). As of 2025; Original study or audit by the named authors/organization. ^f1

- On 30 annotated Java projects, missing-dependency detection averaged 91.74% precision and 92.30% recall; the reference was expert annotation, not runtime execution. "an average precision of 91.74% and a recall of 92.30%" (Section IV-E, printed p.8). As of 2025; Original study or audit by the named authors/organization. ^f2

## Views

- Xiao and colleagues argue that checking declared SBOMs against artifacts can expose omissions that weaken vulnerability management. Confidence is not quantified in the checked passages. ^v1

## Summary

JBomAudit infers dependency trees from Java artifacts and compares them with SBOM declarations. Its measurement finds omissions, while a smaller annotated project set tests the auditing tool. Static inference and selected version resolution limit conclusions about executed code, exploitability or comprehensive deployed inventories.

## Methods and limits

Two prose-backed factual groups checked; no reliance on flattened table rows. Java scope, unavailable libraries and unresolved dynamic loading constrain results.

## Editions and bibliography

- [Edition read](https://www.ndss-symposium.org/wp-content/uploads/2025-322-paper.pdf)
- NDSS Symposium 2025, 24–28 February
- [Canonical bibliographic record](https://doi.org/10.14722/ndss.2025.240322)

## Reproduction

JBomAudit - Declared Dependencies and Artifact Cross-Checks - Full text preserves the inspected edition. See the dated full-text pass below for conversion scope and limits.
