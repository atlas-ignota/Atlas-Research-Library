---
type: "source"
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "UR IED & EnerVista UR Setup: vulnerabilities fixed in version 8.70"
author: ["GE Vernova Product Security Incident Response Team"]
issued: "2025-12-14"
publisher: "GE Vernova"
report-number: "GES-2025-005; updated 2026-01-22"
link: "https://www.gevernova.com/content/dam/cyber_security/global/en_US/pdfs/ges-2025-005.pdf"
tier: 2
---

# UR IED & EnerVista UR Setup: vulnerabilities fixed in version 8.70

## Provenance
Original public GE security notice, read all four pages. Revision history dates initial release December 14, 2025 and revision January 22, 2026. Cover also abbreviates reference as GES-2025-05; publication number/history use GES-2025-005. Found through delegated common-toolchain research; parent read original extraction.

## Who is behind it
Product manufacturer's PSIRT, crediting Dragos researcher Reid Wightman. Primary authority on affected versions and fixes; vendor controls severity and feasibility assessments.

## Facts
- EnerVista is compatible with "all UR relay applications" (p.2). Original platform description, January 2026. ^f1
- Pre-8.70 Setup has firmware-package path handling allowing attackers to "manipulate and send incorrect files" (p.3). UR devices at 8.60+ validate firmware files, reducing impact. Original vulnerability disclosure, January 2026. ^f2
- DLL substitution requires an already compromised host; affected Setup versions are below 8.70 (p.3). Exact prerequisite: "gets compromised". Original disclosure, January 2026. ^f3
- UR also inherits VxWorks flaws; for the memory-allocator issue GE identified "no feasible exploit vectors" (p.2). It reports "no reported cybersecurity attacks" exploiting the notice's vulnerabilities (p.1). Original vendor status, January 2026. ^f4

## Views
- GE recommends updating device firmware and the configuration tool; the tool can be updated independently (p.3). Remediation recommendation, no deployment uptake measured. ^v1
- Library inference: shared setup tools and underlying platforms deserve inventory alongside relay brands. This notice establishes common dependencies, not successful compromise of redundant systems or a cross-vendor exploit. ^v2

## Summary
A contemporary example of engineering-software and embedded-platform exposure across a relay family, with important prerequisites and mitigations.

## Key numbers
- Tool fix: 8.70; device firmware-file validation: 8.60+ (f2–f3). Exact affected firmware bands vary by CVE; consult original.

## Methods and limits
Coordinated vendor disclosure, not an incident study or laboratory test of A/B protection. CVSS tool vectors specify physical access/high privileges; do not retell the firmware-package issue as unauthenticated remote fleet takeover.
