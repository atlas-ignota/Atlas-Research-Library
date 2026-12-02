---
type: source
kind: paper
title: Am I Infected? Lessons from Operating a Large-Scale IoT Security Diagnostic Service
author:
  - Sasaki, Takayuki
  - Inazawa, Tomoya
  - Yamaguchi, Youhei
  - Parkin, Simon
  - van Eeten, Michel
  - Yoshioka, Katsunari
  - Matsumoto, Tsutomu
issued: "2025"
venue: 34th USENIX Security Symposium (USENIX Security 25)
pages: 1493–1510
related-arxiv: "2501.07326"
original: https://www.usenix.org/system/files/usenixsecurity25-sasaki.pdf
publisher: USENIX Association
link: https://www.usenix.org/conference/usenixsecurity25/presentation/sasaki
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
  - Cyber and infrastructure resilience
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Am I Infected? Lessons from Operating a Large-Scale IoT Security Diagnostic Service

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Both selected facts hold directly in body text; no reliance on flattened Table 5 needed. Clean scan is operational endpoint, not verified durable eradication. Actual configured passwords were not checked. Related preprint 2501.07326 lookup failed HTTP 429; publisher-edition bibliography remains page-derived.

Read source: [original](https://www.usenix.org/system/files/usenixsecurity25-sasaki.pdf).

## Who is behind it

Yokohama National University/TU Delft researchers operating the service: direct operational access, not independent evaluation.

## Facts

- Of 171 notified malware-positive users, 108 returned, but only "67 (39%)" rechecked at least 24 hours later; 59 of those 67 scanned clean (§5.2, p.1502). Original February 2022–May 2024 service observations. ^f1
- Malware detection matched the user’s IP against honeypot/darknet observations from the "past 24 hours"; inactive malware could be missed (§3.1, p.1496). Original description of the 2022–2024 service, with provisional matching window. ^f2

## Views

- Sasaki and colleagues warn about false reassurance, because a negative external scan can miss inactive malware (§7); they favor clearer communication of diagnostic limits. ^v1

## Summary

The service connects malware notifications with subsequent user visits and scan outcomes. Its usefulness is that these stages remain distinguishable: a user can return without allowing the observation window to clear, and a later scan can be negative without proving that every malicious component was removed. The checked follow-up count therefore measures a selected subset of originally notified users. The detection mechanism relies on recent external observations associated with an IP address. It does not inspect every device state or establish durable eradication, and the study does not causally isolate the benefit of notification.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Self-selected service users and incomplete follow-up. Inactive malware can be invisible; actual configured passwords were not checked. Negative scans are not credential-revocation or durable-eradication tests. No raw-data replication.

## Other versions

Related [arXiv preprint](https://arxiv.org/abs/2501.07326), not separately read; metadata helper failed HTTP 429. This note concerns the published USENIX edition.
