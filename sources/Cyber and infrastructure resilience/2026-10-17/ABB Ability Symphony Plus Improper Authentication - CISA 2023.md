---
type: "source"
author: ["Cybersecurity and Infrastructure Security Agency"]
publisher: "CISA"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "ABB Ability Symphony Plus"
issued: "2023-03-09"
report-number: "ICSA-23-068-03"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-23-068-03"
tier: 1
---

# ABB Ability Symphony Plus

**Provenance.** Clean original CISA advisory fetched and read. Release date is March 9, not later CSAF creation. ABB Ability Symphony Plus Improper Authentication - CISA 2023 - Full text retains substantive sections.

**Who is behind it.** CISA repeats ABB's public disclosure; no independent exploit or protective-module test.

## Facts

- CVE-2023-0228 permits an unauthorized client on the HMI network to impersonate a legitimate S+ Operations client, “reading any data and changing its configuration” (§3.2.1). As of March 9, 2023; vendor report relayed by CISA. ^f1
- Potential consequences include “unexpected operation of equipment” (§3.2.1). Affected S+ Operations releases include 2.x and 3.x versions listed in §3.1; this is not a field incident. Same origin and date. ^f2

## Views

- ABB recommends “Enable host authentication and data integrity via IPsec” (§4) and version-specific updates. Listed 2023 update dates are plans in this disclosure, not verified installation or completion. ^v1

## Summary

The vulnerability concerns the operations/HMI-server trust boundary. It does not establish code execution on SPTPS13/TP01 or defeat of an independent trip. The vector requires adjacent-network access. This record and ABB's underlying advisory describe one evidence base.

## Key numbers

- One CVE; no affected-plant count.

## Methods and limits

Government notice from vendor disclosure; no physical protection test.
