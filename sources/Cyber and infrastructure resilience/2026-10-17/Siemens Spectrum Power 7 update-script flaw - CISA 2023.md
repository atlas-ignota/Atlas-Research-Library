---
type: "source"
kind: "report"
title: "Siemens Spectrum Power 7"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2023-09-21"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-23-264-02"
report-number: "ICSA-23-264-02; Siemens SSA-357182; CVE-2023-38557"
tier: 3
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

# Siemens Spectrum Power 7 update-script flaw

**Provenance.** Read CISA bulletin and linked Siemens SSA-357182 V1.0, dated September 14, 2023. Companion vendor disclosure: https://cert-portal.siemens.com/productcert/html/ssa-357182.html .

**Who is behind it.** CISA and Siemens ProductCERT, crediting Tyler Webb of Dragos. Product-specific disclosure, not a production attack study.

## Facts

- Spectrum Power 7 "versions prior to V23Q3" are affected; the vendor released V23Q3 (§§3.1, 4). Original vendor disclosure repeated September 2023; no exact release day established. ^f1
- Incorrect permissions on an update script allow an "authenticated local attacker" to "inject arbitrary code and escalate privileges" (§3.2.1). The CVSS vector requires high privileges; this is not an initial-access mechanism. ^f2
- CISA says "not exploitable remotely" and "No known public exploitation" (§4). Agency knowledge as of September 21, 2023. ^f3

## Views

Siemens recommends controlled updating and independent grid protection; no measured multi-centre consequences.
