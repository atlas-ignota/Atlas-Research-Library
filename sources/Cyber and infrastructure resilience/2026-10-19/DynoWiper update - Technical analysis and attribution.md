---
type: source
kind: post
title: "DynoWiper update: Technical analysis and attribution"
author: ["ESET Research"]
issued: 2026-01-30
publisher: "WeLiveSecurity / ESET"
link: "https://www.welivesecurity.com/en/eset-research/dynowiper-update-technical-analysis-attribution/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DynoWiper update: Technical analysis and attribution

**Provenance.** Primary vendor analysis, found by targeted search; read webpage and helper extraction. Earlier [January 23 announcement](https://www.welivesecurity.com/en/eset-research/eset-research-sandworm-cyberattack-poland-power-grid-late-2025/) links to this update; retain its qualifications.

**Who is behind it.** ESET malware researchers; original telemetry and code comparison. ESET also evaluates its own protection product.

## Facts

- Three variants deployed December 29, 2025; ESET PROTECT apparently "interfered with the execution" (DynoWiper section; original telemetry, published January 30). ^f1
- Examined samples "focus solely on the IT environment" (DynoWiper; original analysis). ESET leaves open OT functionality elsewhere in the chain. ^f2

## Views

- "We attribute DynoWiper to Sandworm with medium confidence." (Attribution). Applies to data wiping; based on malware/deployment similarities and targeting history. ESET lacks initial-access visibility and allows another group's preparatory role. ^v1

## Summary

ESET compares DynoWiper with ZOV and historical Group Policy deployment. Its scoped attribution differs from CERT's infrastructure assessment. It supplies no field-device damage inventory or restoration chronology.

## Key numbers

Three variants, one day (DynoWiper).

## Methods and limits

Code and vendor telemetry; incomplete attack-chain visibility.

## Full-text availability

plain "All rights reserved" and no reuse licence: footer says "All rights reserved."
