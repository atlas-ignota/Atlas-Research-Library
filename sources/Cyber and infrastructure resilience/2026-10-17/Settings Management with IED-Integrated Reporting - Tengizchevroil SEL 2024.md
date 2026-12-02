---
type: source
kind: paper
title: "Settings Management with IED-Integrated Reporting Leads to Enhanced System Benefits"
author: ["Heshami, Kamran","Mendiola, Michael T.","Mudugamuwa, Nilushan K.","Watkins, Matthew"]
issued: 2024-09-16
publisher: "2024 IEEE IAS Petroleum and Chemical Industry Technical Conference (PCIC)"
link: "http://dx.doi.org/10.1109/PCIC47799.2024.10832162"
doi: "10.1109/pcic47799.2024.10832162"
accessed: 2026-10-17
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Relay settings management and engineering workforce"]
found-by: codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Settings Management with IED-Integrated Reporting Leads to Enhanced System Benefits

**Provenance.** Read [SEL's author PDF](https://selinc.com/api/download/140317/), especially §§III–IV,VI–VIII. Bib title matches. Bib dates September16; PDF cover says September11–14. Keep that discrepancy; do not infer an event date. No full text: notice requires permission for "redistribution to servers or lists" (cover).

**Who is behind it.** Tengizchevroil engineers and SEL engineering staff; operator/vendor account of their own installation, with product interest and no independent effect measurement.

## Facts

- Installation includes "over 12,000 protective relays" and nineteen EWS servers (§IV,p.2), synchronizing to primary/backup global workstations (§IV,p.3). Original implementation report,2024. ^f1
- Operators compare device readback with the "latest settings file backup"; revision history and firmware/serial/location records support maintenance (§VI,pp.4–5). Original implementation account. ^f2
- One non-cyber construction-area power loss was restored "within 10 minutes" using historical load trends (§VII.A,p.5). Original operator account; not restoration of attacked controller firmware. ^f3

## Views

- Authors attribute faster troubleshooting to integrated settings and event histories (§VIII,p.9); no controlled comparison. ^v1

## Summary

Versioned settings and approved firmware identity support engineering validation. Networked synchronization does not establish that any copy is offline.

## Key numbers

- 12,000-plus devices; nineteen local servers (f1).

## Methods and limits

Three illustrative operational events; no adversarial restore or offline-copy test.
