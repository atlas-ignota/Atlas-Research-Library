---
type: "source"
kind: "report"
title: "A Security Analysis of Radio Remote Controllers for Industrial Applications"
author: ["Andersson, Jonathan","Balduzzi, Marco","Hilt, Stephen","Lin, Philippe","Maggi, Federico","Urano, Akira","Vosseler, Rainer"]
issued: "2019-01-15"
publisher: "Trend Micro Research"
link: "https://documents.trendmicro.com/assets/white_papers/wp-a-security-analysis-of-radio-remote-controllers.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Security Analysis of Radio Remote Controllers for Industrial Applications

**Provenance.** Original report; executive overview, study scope and §4.3 read. [Author's publication record](https://trustial.org/publications/andersson_industrialradioswp_tr_2019/) supplies full byline and 15 January 2019 date; PDF copyright year is 2018.

**Who is behind it.** Security-vendor researchers testing industrial radios; the broad installed-unit rhetoric is not an audited fleet census. Full text unavailable: plain "All rights reserved" and no reuse licence (closing rights notice).

## Facts

- Seven vendors' devices were tested; the report says "seven popular vendors" (Executive Summary). As of January 2019; original lab/on-site research. ^f1
- In the e-stop experiment, injected stops kept "the safety relays off all the time" (§4.3, printed p. 62). Original test result, not a reported malicious field incident. ^f2
- Legitimate restart was immediately disabled again: "disable it immediately" (§4.3, p. 62). Same experiment and date. ^f3

## Views

- Authors recommend rolling codes, maintained firmware and established protocols rather than proprietary obscurity (Recommendations). No stated confidence interval. ^v1

## Summary

Repeated forged emergency-stop commands sustained denial of service despite a legitimate controller. Some busy-channel implementations still succumbed to a nearer or stronger transmitter. This is command acceptance, not merely radio jamming.

## Key numbers

- Seven vendors overall; no per-model success-rate denominator claimed here.

## Methods and limits

- Selected controllers, controlled tests; post-disclosure mitigations vary and 2026 fleet status was not assessed.
