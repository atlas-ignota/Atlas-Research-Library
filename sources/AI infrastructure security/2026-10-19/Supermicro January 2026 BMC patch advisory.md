---
type: source
kind: webpage
title: "Vulnerabilities in Supermicro BMC firmware, January 2026"
author: ["Super Micro Computer, Inc."]
issued: 2026
publisher: "Supermicro"
link: "https://www.supermicro.com/en/support/security_BMC_IPMI_Jan_2026"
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

# Vulnerabilities in Supermicro BMC firmware, January 2026

**Provenance.** Original vendor advisory for CVE-2025-12006 and -12007, followed from Binarly's third installment. Read descriptions, per-CVE tables, transition-update warning and exploitation statement. Month comes from the title; exact shipment dates are not given.

**Who is behind it.** Supermicro supplies the firmware and credits Binarly researchers. This is the vendor's current patch guidance, with independent researcher retesting documented separately.

## Facts

- Fixed-version rows are "MBD-X12STW-F 01.08.08" for -12006 and "MBD-X13SEM-F 01.06.10" for -12007 (Affected products, respective tables). As of October 19, 2026 retrieval; original vendor table, row structure checked; matches the two builds retested by Binarly. ^f1

- The warning says "Some platforms may require transition firmware" (special BMC Firmware installation handling). As of this retrieved advisory; original vendor upgrade constraint. Release notes determine the required intermediate build for each platform. ^f2

- Supermicro remains "currently testing and validating affected products" (Remediation). As of this retrieved advisory; original vendor wording, limiting inference from the advisory month to complete product availability. ^f3

- Supermicro is "not aware of any malicious use" (Exploitation and Public Announcements). As of this retrieved advisory; vendor knowledge statement for these two CVEs. ^f4

## Views

- Supermicro recommends the BMC update and following release-note sequencing. It does not claim that a normal update verifies recovery of an already malicious controller. ^v1

## Summary

The advisory maps two new high-privilege firmware-authentication bugs to fixed builds across motherboard families. The transition-firmware warning matters operationally: a direct jump to a current image may not be supported. The named X12STW-F and X13SEM-F versions agree with Binarly's final retest, while the page itself still describes product validation as ongoing. Exact binary release and operator rollout remain unestablished.

## Key numbers

- Two CVEs, each CVSS 3.1 7.2 / PR:H (Summary). X12STW-F 01.08.08 and X13SEM-F 01.06.10 (Affected products).

## Methods and limits

Version guidance without per-SKU release timestamps or uptake statistics. See [[Sticky Supermicro BMC bugs - final patches and remaining limits]] for the independent retest and root-privilege caveat.
