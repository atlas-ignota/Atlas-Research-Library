---
type: source
kind: webpage
title: "Continued Evolution of Persistence Mechanism Against Cisco Secure Firewall Adaptive Security Appliance and Secure Firewall Threat Defense"
author: ["Cisco"]
issued: 2026-04-23
publisher: "Cisco Security"
link: "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-persist-CISAED25-03"
report-number: "cisco-sa-asaftd-persist-CISAED25-03; version 1.3, 2026-05-19"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Continued Evolution of Persistence Mechanism Against Cisco Secure Firewall Adaptive Security Appliance and Secure Firewall Threat Defense

**Provenance.** Original vendor advisory, first April 23, 2026; May 19 version 1.3 read, particularly affected platforms, detection and cleanup. Found through CISA's April update.

**Who is behind it.** Cisco PSIRT reports its own products and collaboration with CISA. The source is authoritative for supported remediation, not independent proof of successful victim execution.

## Facts
- The persistence location is the "FXOS" base operating system ("Summary"). As of May 2026; vendor description of the newly recognized mechanism, distinct from older ASA ROMMON modifications. ^f1
- Orderly shutdown commands "will not clear the malicious persistent implant" ("Workarounds"). As of May 2026; original vendor guidance. ^f2
- A detection refinement addresses a legitimate process becoming stuck, producing a "false positive" ("Indicators of Compromise"). As of April 30/May 19, 2026; original versioned correction. ^f3

## Views
- To fully remove persistence, Cisco recommends reimaging plus upgrading, treating all compromised-device configuration as untrusted and regenerating passwords, certificates and keys ("Workarounds"). Power removal is temporary alternative guidance with disk-corruption risk; no quantified confidence. ^v1

## Summary
The supported recovery scope includes the FXOS base and configuration secrets, beyond updating the ASA/FTD application image.

## Key numbers
- Fixed-release tables are platform/train-specific; no incident recovery duration or cost is given.

## Methods and limits
Versioned vendor advisory. It documents no completed victim rebuild or replacement. Do not interpret firmware/software upgrade survival as a requirement to replace silicon.
