---
type: source
kind: webpage
title: "Security Bulletin: AMI Baseboard Management Controller (BMC) Firmware Vulnerabilities in NVIDIA DGX-1, DGX-2, and DGX A100 Servers - October 2020"
author: ["NVIDIA"]
issued: 2020-10-28
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5010"
report-number: "5010"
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

# Security Bulletin: AMI Baseboard Management Controller (BMC) Firmware Vulnerabilities in NVIDIA DGX-1, DGX-2, and DGX A100 Servers - October 2020

**Provenance.** Original vendor bulletin, followed backward from the NVIDIA security index. Read CVE descriptions, per-product update rows and revision history. The current header update timestamp is October 5, 2021; the revision history separately preserves the 2020 disclosure and firmware-availability sequence.

**Who is behind it.** NVIDIA is the system vendor integrating AMI BMC firmware. It credits the named external researchers and provides vendor remediation claims, not measured customer adoption.

## Facts

- The bulletin says "All issues require network access to the BMC" (opening). As of October 28, 2020; original vendor reachability qualification. Hard-coded credentials are among the disclosed defects. ^f1

- Updated BMC rows include "3.38.30" for DGX-1, "1.06.06" for DGX-2 and "00.13.16" for DGX A100 (Security Updates). As of the revised bulletin; original vendor version mapping. The A100 row addresses CVE-2020-11487 specifically, not every listed CVE. ^f2

- History records "October 28, 2020" for initial release and "December 1, 2020" for adding the A100 updated version (Revision History). As of December 1, 2020; original document events. November 2 and 3 entries revised projected availability, rather than confirming installation. ^f3

## Views

- NVIDIA recommends firmware containers 20.10.2 (DGX-1), 20.10.7 (DGX-2) and 20.10.9 (A100), plus management-LAN isolation for the older IPMI hash-disclosure issue. ^v1

## Summary

The bulletin is an earlier concrete example of AMI weaknesses reaching GPU servers. It covers hard-coded secrets, signature validation and other management-interface defects. Its revision history makes the patch timeline unusually useful: initial disclosure, changing A100 availability projections and later addition of a fixed version are separate events. No exploitation-in-the-wild or compromised AI workload is reported.

## Key numbers

- Three product-specific BMC versions appear in Facts; their CVE coverage is not identical. Disclosure October 28 and A100 update-table addition December 1, 2020 (history).

## Methods and limits

Current revised bulletin, not a complete archive of each intermediate revision. Exact binary first-publication dates and fleet deployment remain unverified.
