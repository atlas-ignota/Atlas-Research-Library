---
type: source
kind: webpage
title: "Vulnerability in Supermicro BMC IPMI Firmware, January 2025"
author: ["Super Micro Computer, Inc."]
issued: 2025
publisher: "Supermicro"
link: "https://www.supermicro.com/en/support/security_BMC_IPMI_Jan_2025"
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

# Vulnerability in Supermicro BMC IPMI Firmware, January 2025

**Provenance.** Original vendor advisory, linked by Binarly. Read acknowledgment, all three CVE descriptions, affected-product table and remediation/exploitation statements. Month comes from the document title; it gives no exact first-release day.

**Who is behind it.** Supermicro supplies the affected motherboards and credits Alexander Tereshkin of NVIDIA Offensive Security Research for discovery. This corrects an attribution ambiguity: the January bugs are NVIDIA-reported; Binarly later analyzed and bypassed their fixes. Vendor statements about remediation and exploitation are not independent findings.

## Facts

- The vendor credits "Alexander Tereshkin, NVIDIA Offensive Security Research Team" (Acknowledgment). As of the January 2025 advisory; original vendor attribution for CVE-2024-10237, -10238 and -10239. ^f1

- For CVE-2024-10237, an attacker can "bypass the signature verification process" (Summary, CVE row). As of January 2025; original vendor description. The companion bugs concern stack overflows in uploaded-image verification. ^f2

- The fixed-version table includes "X12STW-F 01.05.29" and "X13SEM-F 01.03.38" (Affected products, corresponding motherboard rows). As of the October 19, 2026 page retrieval; original vendor table. These current rows do not prove exact historical shipment dates. ^f3

- The vendor reports no "malicious use of these vulnerabilities in the wild" (Exploitation and Public Announcements). As of this retrieved advisory; vendor knowledge statement, not proof that exploitation never occurred. ^f4

## Views

- Supermicro recommends BMC updates for affected SKUs and management-interface hardening as an immediate workaround. ^v1

## Summary

The advisory covers firmware authentication bypass and two memory-corruption issues in verification of uploaded firmware images. Its table supplies per-motherboard fixed builds, rather than one universal BMC version. It says updated firmware has been created and points to release notes. Later Binarly research demonstrated bypasses of the authentication fix; the January advisory must therefore not be used alone as current assurance. See [[Ghost in the Controller - Binarly Supermicro verification analysis]] and subsequent records.

## Key numbers

- Three initial CVEs; example fixed rows X12STW-F 01.05.29 and X13SEM-F 01.03.38 (Affected products).

## Methods and limits

The current page is not a historical snapshot and supplies no release-day or deployment telemetry. Binarly's later tested builds differ from some vendor-table versions; retain each source's product/version pairing.
