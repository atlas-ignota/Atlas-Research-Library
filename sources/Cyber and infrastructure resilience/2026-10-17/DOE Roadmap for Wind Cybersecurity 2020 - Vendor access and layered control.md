---
type: source
kind: report
title: "Roadmap for Wind Cybersecurity"
author: ["Sanghvi, Anuj","Naughton, Brian","Glenn, Colleen","Gentle, Jake","Johnson, Jay","Stoddard, Jeremiah","White, Jonathan","Hilbert, Nicholas","Freeman, Sarah","Hansen, Shane","Sheng, Shawn"]
issued: 2020
publisher: "US Department of Energy — Wind Energy Technologies Office / Idaho National Laboratory"
link: "https://www.energy.gov/sites/prod/files/2020/07/f76/wind-energy-cybersecurity-roadmap-2020v2.pdf"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Roadmap for Wind Cybersecurity

**Provenance.** Official DOE-hosted roadmap. Read acknowledgments, architecture/threat overview, remote-access and supply-chain sections (printed pp.iv,7–12,39–41); other roadmap material skimmed. Found through vendor-access searches. This note covers the relevant sections rather than claiming a complete review.

**Who is behind it.** WETO-funded INL/NREL/Sandia collaboration with wind-industry input. Named laboratory authors provide technical expertise; some claims derive from unnamed utility interviews and cited research rather than a public field census.

## Facts

- The architecture separates local autonomous response from "plant-level setpoints" and curtailment controlled centrally (p.8). Original technical description, July 2020; not a named maker's deployed permission matrix. ^f1
- Section 6.4 says "remote access to wind turbine equipment from foreign companies is permitted" and explains software patching as a benefit (p.41). Original roadmap assessment, July 2020; no maker, fleet count or authorization procedure is identified. ^f2
- The overview describes remote OT access used by operators, technicians and vendors (p.12); exact term: "vendor use". Original technical synthesis, July 2020. ^f3

## Views

- The authors recommend role-limited access, MFA into the DMZ and another authentication boundary before entering controls; avoiding that deeper remote path is another option (p.39 §6.2.3). Recommendations, not observed installed controls. ^v1

## Summary

This roadmap explains why remote observation, wind-plant commands and local turbine control must be distinguished. Foreign vendor access is expressly acknowledged, but the document does not inventory which vendors can write what. Its protection advice assumes layered boundaries and least privilege rather than treating a VPN as sufficient.

## Key numbers

- No OEM-specific connected-unit or writable-capacity count in reviewed sections.

## Methods and limits

2020 sector synthesis predating KA-SAT. General control and patching capabilities do not establish remote firmware/protection access at every wind farm or who approves actual sessions.
