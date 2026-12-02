---
type: "source"
kind: "report"
title: "AREVA e-terrahabitat SCADA systems vulnerabilities"
author: ["Taschner, Chris"]
issued: "2009-02-05"
publisher: "CERT Coordination Center, Carnegie Mellon University Software Engineering Institute"
link: "https://kb.cert.org/vuls/id/337569"
report-number: "VU#337569; AREVA ATD-08-002"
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

# AREVA e-terrahabitat SCADA systems vulnerabilities

**Provenance.** CERT/CC vulnerability note, original February 5, revised February 17, 2009; read description, impact, solution and embedded AREVA statement. ATD-08-002 itself was not obtained.

**Who is behind it.** CERT/CC author Chris Taschner; vendor confirmation and findings credited to C4 researchers, Idaho National Labs and DHS CSSP. Coordinated technical disclosure; not an independent deployment census.

## Facts

- CERT identifies e-terrahabitat as an EMS core component and says "these issues affect versions 5.7 and earlier" (Description). Original coordinated disclosure, 2009; CVE-2009-0210 through -0214 cover overflow, denial of service and privilege escalation. ^f1
- It describes an "unauthenticated attacker" potentially gaining application or administrator privilege to "execute arbitrary commands" or "cause a vulnerable system to crash" (Impact). Original disclosure; physical grid effects are not demonstrated. ^f2
- Versions 5.5–5.7 should apply "e-terrahabitat_560_P20081030_SEC patch" (Solution). Older users are advised to upgrade to 5.6 or above; AREVA's February 3 statement confirms patching guidance was issued. The patch's date-like identifier is not proof of its release day. ^f3

## Views

CERT recommends restricting network access to trusted hosts (Solution). No common-mode loss estimate is provided.

## Summary

This is historical evidence of serious weaknesses in an EMS platform, with vendor-confirmed remediation and no requirement for prior authentication in the impact statement. It cannot establish that later GE Vernova e-terra or GridOS versions contain those flaws.

## Key numbers

Five CVEs; affected boundary and remediation in f1/f3.

## Methods and limits

Original vendor bulletin not independently read; version history and corporate succession must not be used to infer current vulnerable installations.
