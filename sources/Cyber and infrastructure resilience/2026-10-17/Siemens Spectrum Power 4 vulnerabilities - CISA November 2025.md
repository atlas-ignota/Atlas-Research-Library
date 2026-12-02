---
type: "source"
kind: "report"
title: "Siemens Spectrum Power 4"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2025-11-13"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-25-317-12"
report-number: "ICSA-25-317-12; Siemens SSA-339694"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Siemens Spectrum Power 4 vulnerabilities: CISA November 2025

**Provenance.** Read CISA's original republication and Siemens SSA-339694 V1.0, published November 11, 2025. Both were retrieved with fetch-source; the browser's direct CISA request failed. These are companion versions of the same disclosure, kept together.

**Who is behind it.** CISA republishes Siemens ProductCERT's vendor assessment; Limes Security's Felix Eberstaller and Sixtus Leonhardsberger are credited. Vendor expertise is primary for versions, but no independent field-exploitation study is supplied.

## Facts

- Affected releases are "Versions prior to V4.70 SP12 Update 2" (CISA §3.1); the stated remedy is "Update to V4.70 SP12 Update 2 or later version" (§4). Original vendor disclosure repeated by CISA, November 2025; bulletin date does not establish the update's exact availability day. ^f1
- CVE-2024-32011 allows network commands as application administrator; its vector specifies "PR:L" (§3.2.4). Other listed CVEs, -32008/-32009/-32010/-32014, concern local privilege or credential handling. Original disclosure; the network case requires an existing low-privilege foothold. ^f2
- CISA records "No known public exploitation" targeting these flaws (§4). Agency knowledge as of November 13, 2025, not a 2026 census or assurance of no private exploitation. ^f3

## Views

- Siemens recommends controlled updating, segmentation and checking independent grid-protection measures ([SSA-339694](https://cert-portal.siemens.com/productcert/html/ssa-339694.html), General Security Recommendations). These are mitigations, not measured preservation of grid service. ^v1

## Summary

A central SCADA/EMS platform contains both network and local routes to privileged execution. The headline about remote exploitation must be interpreted with the per-CVE prerequisites. Neither source counts affected U.S. centres or models a multi-operator outage.

## Key numbers

Five CVEs; affected/fixed boundary in f1.

## Methods and limits

CISA stopped maintaining Siemens ICS advisories beyond initial publication from January 10, 2023; the vendor companion was checked in this session. No live-installation assessment performed.
