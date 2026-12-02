---
type: source
kind: article
title: "Lunex Unmasked: A New Information Stealer Deployed Through BYOVD"
author: ["Downing, Rhys"]
issued: 2026-09-24
publisher: "Ontinue"
link: "https://www.ontinue.com/resource/lunex-unmasked-a-new-information-stealer-deployed-through-byovd/"
tier: 2
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Lunex Unmasked: A New Information Stealer Deployed Through BYOVD

## Provenance
Read the incident/sample analysis, especially Stage 3 and Conclusion, following an exact AMD-driver exploitation search. Companion IOC file linked by the article was checked by the reading agent. No credentials or endpoint secrets reproduced.

## Who is behind it
Managed security vendor reverse-engineers an observed malware chain. Relevant incident access, proprietary visibility and promotional incentives. Several broad compatibility/signature claims lack detailed public validation.

## Facts
- Stage 3 identifies AMD's PDFWKRNL.sys as the "USB-C Power Delivery Firmware Update Utility Driver" and ties its IOCTL access flaw to CVE-2023-20598. As reported September 2026; original sample analysis. ^f1
- The chain uses "PDB-guided callback zeroing rather than blind process termination" (Stage 3). Same report; original host-kernel security-disabling behavior, not GPU-resident compute. ^f2

## Views
Ontinue reports HVCI and the then-current vulnerable-driver blocklist failed to prevent loading this variant (Conclusion). Attribute this to Ontinue: precise OS build, policy configuration and test denominator are absent. ^v1

## Summary
The recovered chain loads a vulnerable AMD-signed Windows driver and uses host-kernel memory access to suppress security callbacks. Its loader first obtains elevated authority; the driver is not demonstrated as an unauthenticated GPU-to-host escape.

This is field evidence for malicious abuse of a driver shipped with Radeon software. It does not demonstrate attacker code running on GPU cores, continuing after host termination, or resisting preemption/reset.

The article's assertion about modified signed binaries is insufficiently reconciled with its companion IOC description of a valid signature. Do not generalize that claim into a signature-verification bypass. [[EDR killers explained - ESET AMD driver observation]] independently records the same sample hash.

## Key numbers
One analyzed chain; no prevalence or containment-success denominator.

## Methods and limits
Vendor incident/sample analysis; broad all-build claims unverified. No hostile GPU stopping or state-preservation test. No full text made.
