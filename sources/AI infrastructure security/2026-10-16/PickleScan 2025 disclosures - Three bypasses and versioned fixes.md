---
type: "source"
kind: "post"
title: "PyTorch Users at Risk: Unveiling 3 Zero-Day PickleScan Vulnerabilities"
author: ["Cohen, David"]
issued: "2025-12-02"
publisher: "JFrog"
link: "https://jfrog.com/blog/unveiling-3-zero-day-vulnerabilities-in-picklescan/"
bib: "page"
tier: 2
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PyTorch Users at Risk: Unveiling 3 Zero-Day PickleScan Vulnerabilities

## Provenance
JFrog's original technical disclosure, found through scanner-bypass searches. Read the three mechanisms and disclosure/fix chronology from the fetched page. No exploit was run or published-model census attempted in this library session.

## Who is behind it
David Cohen reports JFrog's own vulnerability discoveries. His employer sells a competing/partner model scanner and favors a maintained denylist approach. Its claim to find critical bypasses is supported by mechanisms and named CVEs, while broad industry-standard and safety claims are promotional.

## Facts
- CVE-2025-10155 is a “File Extension Bypass”: a plain Pickle renamed to .bin/.pt was routed to incompatible PyTorch parsing rather than analyzed by content (Vulnerability 1). Original controlled test, disclosed December 2025; errors/skips differ from an affirmative safe verdict. ^f1
- CVE-2025-10156 concerns “CRC Bypass in ZIP Archives”: PickleScan rejected corrupted CRC data that PyTorch could still load (Vulnerability 2). Original parser-discrepancy demonstration, December 2025. No prevalence denominator or discovered attacker-upload count. ^f2
- CVE-2025-10157 left some alternative import paths labeled “Suspicious” instead of “Dangerous” (Vulnerability 3). Original controlled example, December 2025. This is weakened categorization, not complete absence of a warning. ^f3
- Reported chronology: June 29, 2025 notification, and “September 2, 2025” fixes in “version 0.0.31” (Vulnerabilities disclosures). Original discoverer account; publication was December 2, after the stated fixes. ^f4

## Views
- Cohen argues parser behavior must match the framework loader and advocates continuously maintained dangerous-function detection (How Does the Industry Currently Address This Security Gap). No quantitative corpus-wide recall or fixed-version retest is reported. ^v1

## Summary
The three disclosures show different ways a scanner can provide incomplete protection: selecting the wrong decoder because of an extension, stopping at an archive error that the real loader tolerates, or assigning only a suspicious label to a risky import path. Keeping those outcomes separate matters when measuring misses. A failed scan should be counted in coverage, and a suspicious warning is distinct from a clean result.

The chronology also limits interpretation. JFrog says all three were fixed in PickleScan 0.0.31 in September, three months before its public article. These demonstrations therefore cannot establish that the same cases bypass a current Hugging Face deployment. Nor does the post count malicious models in the wild. It is useful versioned evidence of failure mechanisms and responsible disclosure, with a commercial interest in showing why deeper scanning is useful. Future benchmark comparisons need exact scanner versions, error handling and policy thresholds rather than simply inheriting a headline about complete evasion.

## Key numbers
- Three CVEs; reported June 29 notification and September 2, 2025 fix in 0.0.31 (f1–f4).

## Methods and limits
Selected proof-of-concept cases, source-code reasoning and vendor-reported chronology. Maintainer commits and current hub deployment not independently audited. No statistical detection rate or real-artifact denominator.
