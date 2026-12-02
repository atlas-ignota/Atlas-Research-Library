---
type: source
kind: report
title: "Russian Government Cyber Activity Targeting Energy and Other Critical Infrastructure Sectors"
author: ["US Department of Homeland Security","Federal Bureau of Investigation"]
issued: 2018-03-15
publisher: "DHS / FBI — hosted by CISA"
link: "https://www.cisa.gov/news-events/alerts/2018/03/15/russian-government-cyber-activity-targeting-energy-and-other-critical-infrastructure-sectors"
report-number: "TA18-074A"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Russian Government Cyber Activity Targeting Energy and Other Critical Infrastructure Sectors

**Provenance.** Official joint technical alert, initial March 15 and revision March 16, 2018. Primary agent and parallel reader examined overview, supplier staging, remote-access and ICS-targeting passages. CISA's current page preserves the alert while noting some IOC downloads are no longer available.

**Who is behind it.** DHS/FBI incident investigation and state attribution. Most victims remain unnamed, and public evidence cannot establish individual OEM privileges or verify complete campaign scope.

## Facts

- Trusted third-party suppliers served as "staging targets" for access to intended organizations (Description → Stage 1). Original DHS/FBI investigation, as of 2018-03-16. ^f1
- Actors used staging infrastructure to reach several intended targets through "VPN, RDP, and Outlook Web Access" (Stage 7). Original agency finding, 2018-03-16; this does not identify a particular equipment maker. ^f2
- Corporate systems contained control-system output from generation facilities, and actors copied access profiles and viewed an HMI: DHS reconstructed "screenshot fragments" (Targeting of ICS and SCADA Infrastructure). Original finding, 2018-03-16. ^f3

## Views

- DHS/FBI assess this as Russian government activity and recommend layered access controls and monitoring. Attribution is the agencies' judgment; plant-destruction effects are not reported. ^v1

## Summary

This campaign demonstrates supplier-to-target pivots and collection of industrial access information. The public report supports reconnaissance, remote network access and Windows administrative changes, with evidence of industrial visualization. It does not establish that actors sent process commands through that HMI or changed plant setpoints, firmware or protection.

## Key numbers

- Several intended targets reached via staging infrastructure (Stage 7); no named OEM fleet or MW total.

## Methods and limits

The broad energy-sector campaign is not a census of maker diagnostic connections. No customer session approval, physical enablement or per-equipment permissions are supplied. Windows administrative rights should remain distinct from proven control-write authority.
