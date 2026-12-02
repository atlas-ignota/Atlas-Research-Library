---
type: "source"
author: ["Siemens ProductCERT"]
publisher: "Siemens"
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
title: "SSA-451445: Multiple Vulnerabilities in SPPA-T3000"
issued: "2019-12-10"
report-number: "SSA-451445, V1.2; updated 2022-02-17"
link: "https://cert-portal.siemens.com/productcert/html/ssa-451445.html"
tier: 2
---

# SSA-451445: Multiple Vulnerabilities in SPPA-T3000

**Provenance.** Read the official advisory; publication and latest-update dates are distinguished. Found through original turbine-platform research.

**Who is behind it.** Vendor ProductCERT credits Kaspersky, Positive Technologies and Biznet researchers. Vendor confirmation and remediation for overlapping discoveries, not independent replication.

## Facts

- Exploitation “requires access to either Application- or Automation Highway” (Summary). As of February 17, 2022; original vendor scope statement. ^f1
- “The AdminService is available without authentication on the Application Server.” (CVE-2019-18283). The advisory describes arbitrary-code execution. Original vendor confirmation of externally discovered weakness. ^f2

## Views

- Siemens recommends Application Server R8.2 SP2 and released MS3000 configuration mitigations, plus restricting both highways (Affected Products; Workarounds). These differ from a universal patch or open-internet vulnerability claim. ^v1

## Summary

The advisory separates Application Server versions before R8.2 SP2 from MS3000 Migration Server applicability. It explicitly conditions exposure on plant-network access and recommended segmentation. Those boundaries matter when evaluating an attacker already holding plant control. It neither maps all emergency protections nor demonstrates defeat of separate safety hardware.

## Key numbers

- Initial publication December 10, 2019; V1.2 February 17, 2022.

## Methods and limits

Vendor vulnerability record; no physical protection test or installed patch census.
