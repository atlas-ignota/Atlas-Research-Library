---
type: source
kind: post
title: "How We Hacked Thousands of Data Centers in Minutes Using a 20-Year-Old Vulnerability"
author: ["Katchinskiy, Michael"]
issued: 2026-07-29
publisher: "Lava"
link: "https://lava.security/blog/bmc-exposure-alert"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How We Hacked Thousands of Data Centers in Minutes Using a 20-Year-Old Vulnerability

**Provenance.** Original internet-measurement and password-recovery report, found while searching for BMC exploitation in AI infrastructure. Read methods, per-endpoint caveats, GPU-provider tests, lab timing, ransom-note observation and vendor responses. Another indexed publisher URL for the same title is https://lavahq.io/research/bmc-exposure-alert ; not separately read. No full text: plain "All rights reserved" and no reuse licence; footer says "All Rights Reserved 2026".

**Who is behind it.** Lava sells AI/data-centre security and frames the work in its FORGE programme. Its title implies widespread data-centre access more strongly than its methods: external endpoints were not authenticated into. Vendor reactions are reported by Lava, not separately verified statements.

## Facts

- A Shodan-derived query on "May 6, 2026" returned "36,872 unique hosts" exposing IPMI (Scanning the Internet). As of that scan day; original measurement of internet-reachable UDP/623 hosts, not distinct facilities or AI clusters. ^f1

- Of that exposed cohort, "24,650 (66.9%)" returned pre-authentication RAKP material (What We Found, matching table row). As of the study's May–July 2026 measurements; exact per-endpoint test dates unstated. Original test result, not successful-login or compromise count. ^f2

- For two X13DEM endpoints at an unnamed GPU provider, researchers "did not submit the recovered credentials" (The Supermicro Pattern). As of the study; original offline recovery only. Provider later fixed exposure, but neither testing nor remediation day is specified. ^f3

- An exposed iLO page displayed a ransom demand, but Lava "could not confirm" host encryption (A Ransom Note on an Exposed BMC Interface). As of the study; original page observation and explicit incident limit, not a verified ransomware encryption or AI-cluster compromise. ^f4

## Views

- Lava argues that factory-password formats and exposed IPMI combine to create an easily missed management-plane risk. It recommends private management access, password replacement and separate monitoring. Its general multi-tenant blast-radius claims exceed the measured authentication-free recovery experiments. ^v1

## Summary

The report distinguishes exposed hosts, endpoints returning authentication material, offline weak-password matches, targeted recovery and a visible sign of past management-interface access. That separation is essential to interpreting the headline. Lava reports notifying Supermicro in June 2026 and says both Supermicro and HPE were considering stronger future factory passwords; it supplies no shipped password-policy fix or dated fleet remediation. The existing protocol weakness is not itself a new 2026 CVE.

## Key numbers

- May 6 exposure cohort 36,872 hosts; 24,650 returned RAKP material (66.9%) (methods/table). Lab HPE recovery with eight RTX 6000 PRO GPUs is about 32 seconds per response (Testing Our Own HPE iLO System), distinct from the broader disclosure description of under 30 minutes.

## Methods and limits

No external authentication in the described GPU-provider tests, no facility denominator, no recovered credentials retained here, no confirmed encrypted host or model theft. Exact dates are unavailable for the provider tests, ransom-page observation and fixes. [[iLOBleed - original firmware implant report and fake upgrades]] is a separate, stronger implant case.
