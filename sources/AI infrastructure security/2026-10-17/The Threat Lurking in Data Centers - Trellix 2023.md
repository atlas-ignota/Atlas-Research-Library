---
type: "source"
kind: "post"
title: "The Threat Lurking in Data Centers – Hack Power Management Systems, Take All the Power"
author: ["Chick, Jesse","Laulheret, Philippe","Quinn, Sam","Trellix"]
issued: "2023-08-12"
publisher: "Trellix Advanced Research Center"
link: "https://www.trellix.com/blogs/research/the-threat-lurking-in-data-centers/"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Threat Lurking in Data Centers – Hack Power Management Systems, Take All the Power

**Provenance.** Original Trellix research announcement, read from helper-extracted article text after following the CyberPower/Dataprobe lead. The page displays “By Trellix” and explicitly credits Chick, Laulheret and Quinn. Older newsroom URLs and the Japanese version present the same work.

**Who is behind it.** Trellix Advanced Research Center, a security vendor. This is a coordinated vulnerability disclosure and DEF CON presentation announcement; it contains extensive hypothetical impact and product marketing. The embedded demo video was not watched, so this note does not assert its results.

## Facts

- Trellix reports “four vulnerabilities in CyberPower's PowerPanel Enterprise” and “five vulnerabilities in Dataprobe's iBoot Power Distribution Unit” (Introduction). As of August 12, 2023; original researcher report. The four/five split refers to products, not nine bugs in CyberPower alone. ^f1
- The enumerated issues include authentication bypass and authenticated RCE for each product (Introduction, CVE lists). The Dataprobe entries include “CVE-2023-3261: Buffer Overflow (DOS; CVSS 7.5)”; CyberPower includes “CVE-2023-3267: OS Command Injection (Authenticated RCE; CVSS 7.5)”. As of August 2023; original reported vulnerability taxonomy, not physical-effect measurements. ^f2
- Trellix says it had not “discovered any malicious uses in the wild of these exploits” (Impact). As of publication; limited observation, not proof no abuse existed. ^f3
- Both vendors had fixes: “version 2.6.9 of their PowerPanel Enterprise software” and “1.44.08042023 version of the Dataprobe iBoot PDU firmware” (Recommendation). As of August 2023; coordinated researcher report, not customer rollout evidence. ^f4

## Views

- Trellix forecasts that power-management access could cut service, support persistence and enable espionage (Impact). Its claims of damage across many facilities or outages lasting days are scenarios, not measured attacks or observed destruction. ^v1
- Trellix recommends restricting access to the secure intranet and disabling Dataprobe cloud remote access as an additional precaution (Recommendation). No controlled effectiveness evaluation is given. ^v2

## Summary

This announcement covers power-management software and rack-level power switching as a combined data-centre attack surface. Trellix found four major vulnerabilities in CyberPower PowerPanel Enterprise DCIM and five in Dataprobe iBoot PDU. The enumerated classes include authentication bypass, command injection, hard-coded credentials and a denial-of-service overflow. The researchers argue these could be chained to take control of management systems and provide a foothold into connected enterprise networks.

Its strongest evidential use is the existence, product allocation and coordinated remediation of the vulnerability sets. The page is not a detailed independent incident record: its largest outage, hardware-damage, mass-malware and espionage claims are explicitly possible consequences. The announcement’s video and linked DEF CON presentation may hold more demonstration detail but were not reviewed here. Unlike TLStorm’s capacitor experiment, this page’s text does not establish a physical-destruction result. It explicitly reports no malicious use found in the wild at publication. Its historical Censys and Uptime figures are repeated sources and should not be counted as fresh measurements.

## Key numbers

- Four PowerPanel plus five iBoot vulnerabilities (Introduction).
- Reported fixed versions 2.6.9 and 1.44.08042023 (Recommendation).

## Methods and limits

- Original vulnerability-disclosure announcement; public text gives classes and impacts rather than the full technical test record.
- No confirmed production exploitation or equipment destruction. Embedded video not reviewed.
