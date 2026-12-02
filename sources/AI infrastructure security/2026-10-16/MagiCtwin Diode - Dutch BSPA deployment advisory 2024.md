---
type: "source"
kind: "report"
title: "BSPA Assessment of MagiCtwin Diode: Deployment Advisory, Version 2.1"
author: ["Netherlands National Communications Security Agency"]
issued: "2024-12-16"
publisher: "General Intelligence and Security Service, Netherlands"
link: "https://www.aivd.nl/site/binaries/site-content/collections/documents/2024/12/19/magictwin-diode/DA_MagiCtwin%2BDiode%2Bv2.1.pdf"
report-number: "9d7d3716-orl-1.0"
accessed: "2026-10-16"
license: "CC BY-NC-ND"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# BSPA Assessment of MagiCtwin Diode: Deployment Advisory, Version 2.1

**Provenance.** Current functioning AIVD PDF, read through parallel reader; note author rechecked scope and risk paragraphs. Earlier downloaded PDF URLs produced HTML error pages and were discarded from evidentiary use. Scanned/poorly extracted text; no flattened table alignment used for numerical claims.

**Who is behind it.** NLNCSA publishes an SGS Brightsight assessment of Compumatica's product under the Dutch Baseline Product Assessment scheme (BSPA). This is neither Common Criteria EAL7 nor France's CSPN scheme.

## Facts

- Vulnerability analysis and security tests ran between "July 2024 and November 2024" (§6.2, p.12). Original 2024 record for MagiCtwin Diode v7.50.1-5 (§6.3). Months identify the test window, not total development/certification duration or billed labor. ^f1
- Advisory says conformity does not guarantee protection against adversaries with "a high attack potential" (§3.2, p.7), including intelligence services, organized crime and capable researchers. Original 2024 stated assurance limit. ^f2
- Management interfaces lack brute-force protection, and encryption-rule selection uses transport ports; FTP is out of scope and can disclose credentials shared with SFTP (§7.4, p.13). The rule condition is "based solely on the source and destination ports" (same section). Original 2024 deployment warnings, not demonstrated attacks or incidents. ^f3

## Views

- NLNCSA advises restricted trusted management networks, baseline configuration, physical protection and verification of actual protocol ports (§§5,7). ^v1

## Summary

The Dutch advisory is a useful example of an evaluation that publishes operational residuals. It specifies a particular version/use case and a time-boxed assessment, then tells customers which protections the product does not supply. Its statement of conformity is valid only with the prescribed deployment recommendations; changes require renewed assessment.

The assessed installation includes one-way optical transfer and selected proxies/protocols, with management access on both sides. Correct network separation and restricted management are therefore part of the deployment boundary. Management authentication does not automatically resist brute-force attacks. Optional out-of-scope FTP can undermine credential secrecy across protocols. Application-protocol names also do not by themselves select encryption correctly: port-based rules require accurate port configuration.

These are useful engineering limits, rather than evidence that a diode was reversed or that a known operator suffered a breach. BSPA's explicit exclusion of high-attack-potential protection also prevents its conformity statement from being treated as equivalent to the much stronger threat model used in certain CC or NSA evaluations. The July–November 2024 interval concerns analysis/testing and has no published price in the passage read.

## Key numbers

v7.50.1-5;July–November 2024 testing; 16 December 2024 advisory. No certification-cost figure.

## Methods and limits

Time-boxed vulnerability analysis and security testing of the prescribed configuration (§6). Source OCR is imperfect; no table-derived alignment-dependent claim used.
