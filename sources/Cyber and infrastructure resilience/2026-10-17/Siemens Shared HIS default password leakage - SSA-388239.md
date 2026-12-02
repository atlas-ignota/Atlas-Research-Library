---
type: "source"
kind: "report"
title: "SSA-388239: Default Password Leakage affecting the Component Shared HIS used in Spectrum Power Systems"
author: ["Siemens ProductCERT"]
issued: "2022-06-14"
publisher: "Siemens"
link: "https://cert-portal.siemens.com/productcert/html/ssa-388239.html"
report-number: "SSA-388239; CVE-2022-26476"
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

# Default password leakage affecting Shared HIS in Spectrum Power

**Provenance.** Original Siemens advisory V1.0, published and last updated June 14, 2022; read affected-product table, description and mitigations.

**Who is behind it.** Product vendor's incident-response organization; primary disclosure of its component weakness, with a commercial interest in mitigation framing.

## Facts

- Spectrum Power 4, 7 and MGMS are affected only in configurations with "All versions using Shared HIS" (Affected Products and Solution). Original vendor statement as of June 2022; no installed-prevalence count. ^f1
- "An unauthenticated attacker" can access that component "with administrative privileges" using exposed default credentials (CVE-2022-26476). The vector specifies adjacent-network access, "AV:A"; it does not establish unrestricted Internet exploitation or breaker-command authority. ^f2
- The table says "Please contact your local Siemens representative" and provides configuration recommendations rather than a public fixed-release boundary (Remediation; Summary). Original response as of June 14, 2022. ^f3

## Views

- Siemens recommends limiting network access and checking resilient secondary grid protection (General Security Recommendations). This is advice, not an evaluated guarantee against compromised EMS. ^v1

## Summary

A shared component crosses three Spectrum product families, illustrating why product and component inventories both matter. The documented impact is administration of Shared HIS. No exploit prevalence, resulting physical disturbance, or ability to control the entire EMS is shown.

## Key numbers

Three named product families; CVSS v3.1 8.8, CVE-2022-26476 classification section.

## Methods and limits

Affected configuration, network proximity and component privilege are explicit boundaries. An advisory demonstrates a disclosed defect, not simultaneous compromise of all centres using the vendor.
