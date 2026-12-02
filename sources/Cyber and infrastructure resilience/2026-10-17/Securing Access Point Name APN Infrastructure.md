---
type: source
kind: report
title: "Securing Access Point Name (APN) Infrastructure"
author: ["Israel National Cyber Directorate"]
issued: 2025-10-10
publisher: "Inter-American Development Bank"
link: "http://dx.doi.org/10.18235/0013740"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
doi: "10.18235/0013740"
report-number: "B.02"
license: "Redistribution permitted unchanged with attribution to INCD and IDB; copyright page"
status: unreviewed
standing: noncanonical
---

# Securing Access Point Name (APN) Infrastructure

**Provenance.** Official IDB English translation of INCD's 2020 Hebrew guidance, found through government private-APN searches; DOI verified with bib. Read introduction, threats and recommendations; visually checked checklist p. 29. Direct publications PDF returned 403; the [IDB project download](https://www.iadb.org/document.cfm?id=EZIDB0000474-1115190675-14) provided the document. Printed page numbers differ from the 23 PDF sheets, several containing facing-page spreads.

**Who is behind it.** National cybersecurity agency; IDB translates it for regional capacity building. Normative guidance, not a carrier trial. Original vintage is 2020, translation 2025.

## Facts

- Publication permits redistribution with attribution and unchanged content: "may be downloaded, copied, and distributed" (copyright page, PDF sheet 2). Original rights statement as of this edition. ^f1
- Threat catalogue includes carrier-management compromise, unwanted internet connectivity and "malware hopping" within insufficiently separated APNs (printed pp. 20–27). These are scenarios, not measured incidents or prevalence. Original agency taxonomy. ^f2

## Views

- INCD recommends logical endpoint isolation and "blocking internet access" (Table 5 recommendation 3, p. 29); additionally "Apply end-to-end encryption (E2EE) regardless of the private APN infrastructure" (recommendation 17, p. 32). Normative advice, no quantified effectiveness. ^v1
- It recommends provider-side SIM audits, a dedicated DMZ and incident-response arrangements (recommendations 7, 16, 18–25). Same edition; no adoption measurement. ^v2

## Summary

Private APNs can reduce exposed paths while retaining risks from carrier control, authentication, lateral movement and radio infrastructure. The checklist treats routing isolation and cryptographic protection as separate controls.

## Key numbers

No gateway census or intervention effect estimate.

## Methods and limits

Threat model and checklist, spanning general mobile assets rather than only SCADA. Some recommendations reflect Israel's ecosystem and older cellular generations; feasibility for a US water operator requires its actual carrier architecture.
