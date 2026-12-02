---
type: source
kind: webpage
title: "HIGH: Accessible ICS Report"
author: ["The Shadowserver Foundation"]
publisher: "The Shadowserver Foundation"
link: "https://www.shadowserver.org/what-we-do/network-reporting/accessible-ics-report/"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# HIGH: Accessible ICS Report

**Provenance.** Live report specification; description updated August 12, 2026.

**Who is behind it.** Nonprofit scanner/report operator describing its own service.

## Facts

- Daily IPv4 native-protocol probes report responding devices; "do not check for specific vulnerabilities" (Description). Original; 2026-08-12. ^f1
- Fields include ASN, hostname, geography, vendor/model/version, device ID and raw response; hostname "may be from reverse DNS" (Fields). Original; same date. ^f2
- Protocol expansion dates include June 4, 2026 ATG and July 17 KNX tagging (Description): "Tagging added 2026-07-17". Original. ^f3

## Views

- Shadowserver recommends immediate filtering of reported exposures, except known honeypots (Description). ^v1

## Summary

The report supplies attribution clues and repeated exposure observations. Network metadata is not verified equipment ownership. Native-protocol evidence is stronger than an open-port count but still does not establish facility criticality or a particular vulnerability.

## Key numbers

Page heading says 20 protocols; enumerated coverage may change. Do not extrapolate a fixed count across years.

## Methods and limits

No published owners-reached or remediation denominator here; IPv4 only. Coverage changes confound raw time trends.
