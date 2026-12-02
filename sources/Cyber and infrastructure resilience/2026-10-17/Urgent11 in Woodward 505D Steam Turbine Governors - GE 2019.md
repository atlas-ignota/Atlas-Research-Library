---
type: "source"
kind: "report"
title: "Multiple IP vulnerabilities “Urgent/11” in 505D Woodward equipment"
author: ["GE Steam Power, Automation & Controls"]
issued: "2019-10-21"
publisher: "GE Steam Power"
link: "https://www.gevernova.com/content/dam/gepower-steam/global/en_US/documents/security-advisories/CYB-SB-19-0001.pdf"
report-number: "CYB-SB-19-0001"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix", "Turbine protection and digital control dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Multiple IP vulnerabilities “Urgent/11” in 505D Woodward equipment

**Provenance.** Read the official three-page GE customer bulletin, found by following Woodward vulnerability references.

**Who is behind it.** GE integrates Woodward equipment into steam-turbine governors and sells remediation services. OEM disclosure, not independent exploitation research.

## Facts

- The affected product is “505D Woodward equipment” (p.1). GE identifies its supplied steam-turbine governor as built on that product. As of October 21, 2019; original integration confirmation. ^f1
- GE was “still under evaluation to determine the appropriate next steps” (p.2). Its table lists eleven URGENT/11 CVEs; that list does not establish successful exploitation of every CVE on this governor. Original status; vulnerability discovery originates with Armis/Wind River. ^f2

## Views

- GE recommends defense in depth while evaluating the product (p.2). No quantified assurance or trip-chain assessment. ^v1

## Summary

The bulletin connects a general VxWorks network-stack vulnerability family to a named deployed governor product. It says at least one listed vulnerability may affect the supplied system, without identifying a tested physical effect or overspeed bypass. The underlying research is [[URGENT11 - VxWorks vulnerabilities and network mitigations]]; these are overlapping evidence, not independent demonstrations.

## Key numbers

- Eleven CVEs listed on p.2; no affected installation count.

## Methods and limits

OEM applicability notice; no boiler/generator protection architecture.
