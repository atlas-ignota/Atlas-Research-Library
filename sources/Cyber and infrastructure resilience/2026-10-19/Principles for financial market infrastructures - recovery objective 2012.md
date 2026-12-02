---
type: "source"
kind: "standard"
title: "Principles for financial market infrastructures"
author: ["Committee on Payment and Settlement Systems","Technical Committee of the International Organization of Securities Commissions"]
issued: "2012-04-16"
publisher: "Bank for International Settlements and IOSCO"
link: "https://www.bis.org/publications/principles-financial-market-infrastructures.pdf"
report-number: "CPMI Papers 101"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Principles for financial market infrastructures

**Provenance.** Original April 2012 standard (BIS landing page dated 16 April), retrieved through the BIS landing page after its legacy PDF URL redirected to HTML. Read Principle 17, its explanations and the scope relevant to this item; this is a focused reading rather than a review of all 24 principles. Other route to the same work: https://www.bis.org/cpmi/publ/d101a.pdf.

**Who is behind it.** Joint international payment-system and securities-regulator standard setters. This establishes their normative expectations, rather than measuring actual recovery capability. National implementation and oversight determine enforceable requirements.

## Facts

- Principle 17, key consideration 6 requires a continuity plan using a secondary site, designed so critical IT systems can "resume operations within two hours" (p. 94). As of April 2012; original normative text, applicable to disruptive events generally, rather than only malicious cyber incidents. ^f1
- The same consideration separately requires capacity to "complete settlement by the end of the day" even in extreme circumstances (p. 94). As of April 2012; original standard. A day-end settlement result does not establish the two-hour recovery result. ^f2
- Paragraph 3.17.14 says backup systems should ideally begin processing "immediately" and requires timely certainty about every transaction's status (p. 98). As of April 2012; original standard, distinguishing recovery time from the recoverable data state. ^f3
- Paragraph 3.17.19 distinguishes "critical participants" from the FMI itself and contemplates some comparable requirements for them (p. 99). As of April 2012; original standard. It does not automatically impose the entire FMI standard on every broker-dealer or clearing customer. ^f4

## Views

- CPSS-IOSCO recommends geographically distinct secondary-site risk profiles, adequate staffing, possible third-site arrangements and manual processing of time-critical transactions in extreme circumstances (3.17.15, p. 98). The rationale is continuity despite common physical threats. No numerical confidence is given. ^v1
- CPSS-IOSCO recommends testing disruptive scenarios and site switchovers with participants, critical service providers and linked FMIs, then adjusting plans using results (3.17.17, pp. 98-99). This is a prescription, not evidence that tested plans meet their objectives in an actual incident. ^v2

## Summary

Principle 17 is the underlying source for the two-hour objective. Its sixth key consideration sets two distinct expectations: restoration of critical IT operations within two hours of disruption, and completion of settlement by the disrupted day's end. The explanatory text additionally discusses recovery points and transaction-status certainty. Consequently, an annual availability percentage, a backup site's technical switchover time, and an end-of-day settlement total are different measurements from elapsed time to resume critical operations.

The principle's design approach includes operational risk governance, capacity, security, continuity and dependencies. A secondary site must have resources and a sufficiently different geographic risk profile; manual procedures may provide an alternative for time-critical transactions. Regular tests should involve dependent institutions and should result in changes where weaknesses appear.

These provisions supply the comparison standard for payment and settlement infrastructure outages. They do not identify whether a particular incident legally breached an applicable rule. The distinction between an FMI and a critical participant is especially relevant to ICBC Financial Services, which the SEC identifies as a broker-dealer. The companion 2016 cyber guidance supplies the more explicit requirements for safe recovery in cyber scenarios.

## Key numbers

- Two hours to resume critical IT operations; settlement completed by day-end: p. 94, KC17.6; p. 98, paragraph 3.17.14.

## Methods and limits

- Standard-setting text rather than incident observations or performance testing. This note does not assess national adoption or institution-specific legal applicability.
- Full text unavailable: plain "All rights reserved" and no reuse licence for full-document redistribution. The copyright page permits brief attributed excerpts only (PDF p. 2); no full-text copy made.
