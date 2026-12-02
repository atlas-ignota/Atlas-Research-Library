---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA DGX H100 - August 2023"
author: ["NVIDIA"]
issued: 2023-08-28
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5473"
report-number: "5473"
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

# Security Bulletin: NVIDIA DGX H100 - August 2023

**Provenance.** Original vendor bulletin reached from NVIDIA's later HMC/BMC advisory. Read CVE-specific vectors, fixed-version table and revision history. The October 24 revision changes researcher credit; it is not the initial patch announcement.

**Who is behind it.** NVIDIA supplies DGX and reports vulnerabilities found by its own Offensive Security Research team. Product risk ratings and fix claims are vendor assessments; no customer remediation survey is given.

## Facts

- CVE-2023-25528 allows an unauthenticated attacker to "cause a stack overflow" in a web-server plugin (Details, matching CVE row). As of August 28, 2023; original vendor disclosure. Its vector is adjacent-network AV:A, not unrestricted internet reachability. ^f1

- The update row lists affected "All versions prior to 23.08.18" and fixed "23.08.18" (Security Updates, DGX H100 BMC row). As of August 28, 2023; original vendor mapping for the listed CVEs; row and column alignment checked. ^f2

- Initial release is "August 28, 2023"; researcher-credit revision is "October 24, 2023" (Revision History). As of October 24, 2023; original publication events, not proof of an August 18 binary shipment inferred from its version string. ^f3

## Views

- NVIDIA recommends obtaining the update through its Enterprise Support Portal and evaluating configuration-specific risk rather than treating its aggregate rating as universal. ^v1

## Summary

The bulletin covers web-plugin, REST, KVM and IPMI weaknesses in the DGX H100 BMC. The attack prerequisites differ across rows, from unauthenticated adjacent access to authenticated or local interactions. It explicitly maps the listed issues to a repaired BMC version. Its publication and revision dates should accompany the build number; the build string alone is not a patch-release date. The document provides vulnerability and fix evidence without reporting exploitation.

## Key numbers

- The CVE-2023-25528 row scores 8.8 with AV:A/PR:N (Details). Fixed BMC 23.08.18 (Security Updates).

## Methods and limits

No OEM-independent patch retest, exact private-disclosure date, rollout completion or named victim. Do not merge this BMC entry flaw with privileged BMC-to-HMC escalation in the 2025 advisories.
