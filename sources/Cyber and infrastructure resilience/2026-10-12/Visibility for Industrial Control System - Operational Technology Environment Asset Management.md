---
type: source
kind: report
title: "Visibility for Industrial Control System / Operational Technology Environment Asset Management"
author: ["Industrial Control System Community of Interest"]
publisher: "Research Institute for Trustworthy Interconnected Cyber-Physical Systems"
link: "https://ritics.org/wp-content/uploads/2024/05/Visibility-for-ICS-OT-Environment-Asset-Management-070124.pdf"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Visibility for Industrial Control System / Operational Technology Environment Asset Management

**Provenance.** Read passive/active/artefact comparisons and support statement in original 16-page PDF. No publication date located; URL upload date is not issue date. Page references below count PDF pages from one.

**Who is behind it.** ICS-COI/RITICS, supported by NCSC and vendors Claroty, Dragos, Garland Technology and Waterfall Security; explicitly supplementary to formal NCSC guidance. Vendors benefit from visibility-tool adoption.

## Facts
- TAP insertion "does require an outage" (p.6). As of access; original deployment guidance, not measured incidence. ^f1
- Active methods include "OEM approved querying of devices" (p.9); OEM tools/network-device polling can also stimulate passively observed responses. Same date; original description. ^f2
- Artefact information depends on "the date at which the respective files were most recently backed-up" (p.10). Same date; original limitation. ^f3

## Views
- ICS-COI favors complementary passive monitoring, active querying, artefact parsing and host discovery. Native/OEM-verified queries are assessed as lower risk; effectiveness claims lack measured denominators (pp.8–10). ^v1

## Summary
Passive collection's deployment work can itself affect operations. Engineering backups offer another discovery route without probing controllers, but can miss unauthorized assets and local changes. OEM-native traffic and query volume both matter; a protocol label alone is not evidence of safety.

## Key numbers
- No comparative recall, price or failure-rate measurements.

## Methods and limits
Guidance and illustrative case, not controlled evaluation. Broad near-completeness claims are views.
