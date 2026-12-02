---
type: source
kind: webpage
title: "Vulnerabilities in Supermicro BMC Firmware, September 2025"
author: ["Super Micro Computer, Inc."]
issued: 2025
publisher: "Supermicro"
link: "https://www.supermicro.com/en/support/security_BMC_IPMI_Sept_2025"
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

# Vulnerabilities in Supermicro BMC Firmware, September 2025

**Provenance.** Original vendor advisory for CVE-2025-7937 and -6198, found from the security-center index. Read the separate per-CVE fixed-version tables and remediation statement. The title supplies a month, not a precise publication or binary-release day.

**Who is behind it.** Supermicro is the supplier and credits Binarly. Its affected-product and remediation claims are primary vendor statements; awareness of exploitation is limited to the vendor's knowledge.

## Facts

- The -7937 table lists "MBD-X12STW-F 01.07.03"; the -6198 table lists "MBD-X13SEM-F 01.05.01" (Affected products, corresponding CVE and motherboard rows). As of the October 19, 2026 retrieval; original vendor fixed-version claims, with HTML table/row structure checked. ^f1

- The remediation text says the vendor is "currently testing and validating affected products" (Remediation). As of this retrieved advisory; original vendor status statement. Firmware creation and a fixed-version table do not prove all SKUs had shipped binaries on the title month. ^f2

- Supermicro is "not aware of any malicious exploitation" (Exploitation and Public Announcements). As of this retrieved advisory; vendor statement about these two bugs, distinct from CISA's evidence for the separate MegaRAC CVE. ^f3

## Views

- Supermicro directs affected customers to update the BMC and check release notes. Both CVEs are scored as high-privilege network attacks; the advisory supplies no evidence that the update channel itself is unauthenticated. ^v1

## Summary

The vendor acknowledges two firmware verification bypasses and publishes per-board remediation versions. Its table is a useful deployment lead, not the end of the research record: Binarly later bypassed the September fixes and documented another round in January 2026. The advertised versions also differ from some researchers' tested intermediate builds; this note preserves the vendor's exact pairings without treating build numbers as dates.

## Key numbers

- Two CVEs; each is vendor-scored CVSS 3.1 7.2 with PR:H (Summary). Example table pairs appear in Facts.

## Methods and limits

Dynamic current advisory, no dated historical release manifest or fleet-installation evidence. Subsequent endpoint: [[Supermicro January 2026 BMC patch advisory]].
