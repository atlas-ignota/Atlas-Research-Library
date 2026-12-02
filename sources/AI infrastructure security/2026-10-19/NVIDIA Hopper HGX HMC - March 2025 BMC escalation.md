---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA Hopper HGX 8-GPU HMC - March 2025"
author: ["NVIDIA"]
issued: 2025-03-04
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5561"
report-number: "5561"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Bulletin: NVIDIA Hopper HGX 8-GPU HMC - March 2025

**Provenance.** Original vendor bulletin from the NVIDIA security index. Read both CVEs, version table, notes and history. Revision History dates initial release March 4, 2025 even though the header says updated February 28; the note preserves that discrepancy.

**Who is behind it.** NVIDIA supplies HGX and reports its own product vulnerabilities and mitigation. This is a first-party security bulletin, not an exploitation report.

## Facts

- CVE-2024-0114 requires "administrative access on the BMC" to gain HMC administration (Details, matching CVE row). As of March 4, 2025; original vendor description, distinct from an unauthenticated BMC entry route. ^f1

- The update table specifies "1.6.0 and later" (Security Updates, Hopper HGX 8-GPU HMC row). As of March 4, 2025; original vendor fix claim. Listed affected versions are 1.5.0, 1.4.0, 1.3.2 and 1.3.0/1.3.1. ^f2

- Revision History gives "4 March 2025" for "Initial release" (Revision History). As of the retrieved bulletin; original public-document date. The February 28 header timestamp is a separate, inconsistent metadata field and does not establish binary shipment. ^f3

## Views

- NVIDIA says BMC hardening reduces CVE-2024-0114 risk and that the CVSS vector represents a worst-case configuration. Confidence is not quantified. ^v1

## Summary

This advisory establishes a management-layer escalation from an already administered BMC into the HGX controller. The separate CVE-2024-0141 concerns tenant-level GPU access and vBIOS denial of service; it is not evidence of BMC compromise. Both appear in the same update row. Version 1.6.0 is the stated remediation boundary, while the bulletin gives no precise first availability or deployment date.

## Key numbers

- CVE-2024-0114: CVSS 3.1 8.1, PR:H (Details); HMC fix 1.6.0+ (Security Updates).

## Methods and limits

No claim of exploitation, victim, BMC credential acquisition or model theft. A compromised BMC is a prerequisite, not the demonstrated result of this CVE.
