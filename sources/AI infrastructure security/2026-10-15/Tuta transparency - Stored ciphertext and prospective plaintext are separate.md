---
type: "source"
kind: "report"
title: "Transparency Report & Warrant Canary"
author: ["Matthias","Tuta"]
issued: "2016-01-01"
publisher: "Tuta"
link: "https://tuta.com/blog/transparency-report"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Transparency Report & Warrant Canary
**Provenance.** Official continuously updated report, published January 1, 2016 and updated July 1, 2026 on the page. Current2026 counters and the Guide to Types of Requested Data read, alongside older counter headings for context. This is one evolving work, including its German translation.

**Who is behind it.** Tuta (formerly Tutanota) reports its own responses and advocates privacy. The byline gives only Matthias, so no surname is invented. Its statutory explanations and counters are not independently audited court findings.

## Facts
- For January–June 2026, Tuta reports14 stored-content requests and11 court-ordered disclosures of "stored encrypted content data" (current reporting-period list). As of June 30, 2026; original provider counters. They count ciphertext disclosure, not successful decryption. ^f1
- The same period has12 real-time-content requests and6 disclosures (current reporting-period list). Quote: "real time content data". Same as-of; original counters; not necessarily six unique accounts or six plaintext successes. ^f2
- The guide distinguishes future non-E2EE mail that can be supplied in plaintext after an order from E2EE messages and older mail already encrypted on storage. Quote: "cannot be decrypted by us" (Guide,content-data paragraph). As of July 1, 2026 update; original provider capability statement. ^f3

## Views
- Tuta presents encryption as a limit on what it can disclose despite compliance with valid orders; it describes ordinary real-time monitoring as usually three months (Guide). No key-recovery claim or average implementation latency is given. ^v1

## Summary
Tuta supplies a concrete disclosed-output distinction missing from many transparency reports. Stored-content orders result in encrypted mailbox data. Prospective monitoring can capture plaintext where incoming/outgoing mail was not end-to-end encrypted at the provider's boundary. Older plaintext mail has already been encrypted on storage and is not described as recoverable by the provider.

The counters must retain their denominators. Eleven stored-content disclosures in the first half of 2026 do not mean eleven readable mailboxes, and six real-time-content disclosures do not establish the number of plaintext messages or unique targets. The guide's technical claim explains why an order's success can depend on when data crosses the encryption boundary.

For confidential workloads, this points toward evidence intentionally emitted before a protected boundary, or produced by authorized code inside it, as different from later extraction of sealed historical state. It does not demonstrate such logging in an AI system, and future capture cannot reconstruct already-lost past evidence.

## Key numbers
- January 1–June 30, 2026:14/11 stored-content requests/disclosures;12/6 real-time-content requests/disclosures (period list).
- Usually three months for monitoring (Guide), not latency to start monitoring or decrypt storage.

## Methods and limits
Self-reported aggregate counts and provider explanation; no individual orders, installation time or decrypted-message counts. Primary court ruling on the reported2020 monitoring dispute not obtained.
