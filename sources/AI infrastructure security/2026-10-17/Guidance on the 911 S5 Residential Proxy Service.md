---
type: source
kind: report
title: "Guidance on the 911 S5 Residential Proxy Service"
author: ["Federal Bureau of Investigation","Defense Criminal Investigative Service","U.S. Department of Commerce"]
issued: 2024-05-29
publisher: "Internet Crime Complaint Center"
link: "https://www.ic3.gov/PSA/2024/PSA240529"
report-number: "I-052924-PSA"
accessed: 2026-10-17
tier: 3
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Guidance on the 911 S5 Residential Proxy Service

**Provenance.** Original joint public notice, read through fetch-source after finding it alongside DOJ's takedown announcement.

**Who is behind it.** Investigating U.S. agencies notifying victims and recommending mitigations. Primary for their chronology and stated response, but no methodology for the repeated network-size estimate.

## Facts

- The service "began operating in May 2014" (opening). Historical start date asserted by the agencies as of May 29, 2024. ^f1
- It "was taken offline by the administrator in July 2022" (opening). An administrator closure, distinct from the later enforcement action. ^f2
- It rebranded "as Cloudrouter in October 2023" (opening). Official relaunch chronology: roughly 15 months after the earlier closure, not a recovery time after the May 2024 takedown. ^f3
- The headline scale is "over 19 million compromised IP addresses" in over 190 countries (opening). Repeats the enforcement case; IP addresses are not confirmed unique or simultaneous devices here. ^f4
- Backdoors were installed without consent alongside VPN applications, making crime appear to originate at victims' devices (911 S5/Cloudrouter Techniques): "both installed silently". As described May 2024; named software includes MaskVPN, DewVPN and PaladinVPN. ^f5

## Views

- The agencies recommend infection checks, including for employee-owned devices brought into businesses, and patching, antivirus and strong credentials (Mitigations and Security). No measured efficacy or completed cleanup denominator is supplied. ^v1
