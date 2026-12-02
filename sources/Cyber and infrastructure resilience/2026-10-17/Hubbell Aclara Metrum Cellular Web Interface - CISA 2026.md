---
type: "source"
kind: "report"
title: "Hubbell Aclara Metrum Cellular Web Interface"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: "2026-06-23"
publisher: "CISA"
link: "https://www.cisa.gov/news-events/ics-advisories/icsa-26-174-07"
report-number: "ICSA-26-174-07; CVE-2026-1840"
accessed: "2026-10-17"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Hubbell Aclara Metrum Cellular Web Interface

**Provenance.** The CISA HTML page returned 403; read the complete [official CISA CSAF JSON edition](https://raw.githubusercontent.com/cisagov/CSAF/develop/csaf_files/OT/white/2026/icsa-26-174-07.json), including product tree, vulnerability description and mitigation. Found by exact advisory/CVE searches. This machine-readable edition is the same advisory.

**Who is behind it.** CISA coordinates a vulnerability reported by Abhirup Konwar and records vendor mitigation. Official disclosure with product/version scope; no independent installed-population measurement.

## Facts

- Before firmware 2.1.0.105, missing critical-function authentication permits operational-parameter changes and allows an attacker to “trigger system restarts without restriction” (Vulnerability Summary). As of 23 June 2026; original coordinated disclosure, with reported communications-availability impact. The advisory does not demonstrate operation of a supply-disconnect switch. ^f1
- CISA states: “No known public exploitation specifically targeting this vulnerability has been reported to CISA at this time.” (Recommended Practices). As of advisory issuance; original agency knowledge statement, not proof that exploitation is impossible or absent. ^f2

## Views

- Vendor mitigation recorded by CISA is firmware 2.1.0.105. This source supports a communications availability vulnerability; calling it mass load control or unrestricted remote code execution would exceed the text read. ^v1
