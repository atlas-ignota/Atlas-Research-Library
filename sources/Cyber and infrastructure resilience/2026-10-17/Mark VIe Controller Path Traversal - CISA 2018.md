---
type: "source"
author: ["Cybersecurity and Infrastructure Security Agency","National Cybersecurity and Communications Integration Center"]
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
title: "GE Mark VIe, EX2100e, EX2100e_Reg, and LS2100e"
issued: "2018-12-13"
report-number: "ICSA-18-347-04"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-18-347-04"
tier: 1
---

# GE Mark VIe, EX2100e, EX2100e_Reg, and LS2100e

**Provenance.** Agency page failed; read its [official CSAF record](https://raw.githubusercontent.com/cisagov/CSAF/develop/csaf_files/OT/white/2018/icsa-18-347-04.json). JSON title is truncated; full title comes from its revision summary. The record warns conversion may contain inaccuracies. Mark VIe Controller Path Traversal - CISA 2018 - Full text preserves all record fields.

**Who is behind it.** NCCIC/CISA dissemination; Can Demirel of Biznet Bilisim reported the vulnerability. Not an independent safety test.

## Facts

- CVE-2018-19003 path traversal can cause “escalation of privilege and unauthorized access to the controller” (Risk evaluation). As of December 13, 2018; repeats original researcher/vendor disclosure. ^f1
- Mark VIe firmware applicability includes “Versions 03.03.28C to 05.02.04C” (Product tree). The vector requires adjacent-network access. Original agency applicability statement. ^f2
- “No known public exploits specifically target this vulnerability.” (Exploitability). This is the historical disclosure status, not a 2026 assurance. ^f3

## Views

- The record recommends disabling unnecessary web access or vendor updates (Remediations). No claim of independent overspeed protection bypass. ^v1

## Summary

This disclosure reaches Mark VIe controllers and separately named excitation/starter equipment. It establishes a controller web-service trust failure, not a universal defeat of PPRO/VIeS or generator electrical trips. The related [GE bulletin](https://www.gevernova.com/content/dam/cyber_security/global/en_US/pdfs/2018-12-18%20Mark.%20VIe%20Web%20Server%20Update%20v2.pdf) is overlapping evidence.

## Key numbers

- One CVE; no affected-fleet count.

## Methods and limits

Government notice from external report; no physical experiment.
