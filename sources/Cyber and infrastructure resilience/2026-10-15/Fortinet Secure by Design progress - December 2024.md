---
type: source
kind: post
title: "Fortinet’s Secure-by-Design Commitments: Making Measurable Progress in Cybersecurity"
author: ["Windsor, Carl"]
issued: 2024-12-04
publisher: "Fortinet Blog"
link: "https://www.fortinet.com/blog/industry-trends/fortinet-secure-by-design-commitments-making-measureable-progress-in-cybersecurity"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Fortinet Secure by Design progress (December 2024)

## Provenance
Original vendor progress report, sections on patch adoption read with release chronology cross-checks below.

## Who is behind it
Fortinet CISO Carl Windsor describes his own products. Vendor marketing and self-measured adoption, without independent validation.

## Facts
- Auto-update was enabled in 7.2.6 and first triggered in 7.2.7; eligible low-end unmanaged devices used it by default, within mature branches, with customer opt-out (Customer Challenge #2). The phrase is "enabled by default". As of December 2024; original vendor account. ^f1
- The report contrasts about 40,000 upgrades/month with almost 200,000 devices "in just a few days" after 7.2.7 (same section/figures 1–2). As of December 2024; original self-reported comparison, not exploit prevention measured. ^f2
- Cross-check: official [7.2.6 release notes](https://docs2.fortinet.com/document/fortigate/7.2.6/fortios-release-notes/553516) date initial release "2023-09-28"; [7.2.7 guide changelog](https://docs.fortinet.com/document/fortigate/7.2.7/hyperscale-firewall-guide/668462/change-log) dates that guide's initial release February 8, 2024. Both precede the May 2024 pledge (official source pages read; original release chronology, separate from the blog). ^f3

## Views
- Windsor says CISA "inspired our team" to measure/report changes already underway (Measuring Progress section). This supports a reporting influence, not a finding that the pledge initiated auto-updates. ^v1

## Summary
A safer patch-installation default coincides with sharply faster reported uptake. Product scope, opt-out and release-branch limits matter. Chronology prevents assigning the rollout to a later pledge.

## Key numbers
About 40,000/month versus almost 200,000 in days; different release cohorts and windows.

## Methods and limits
Descriptive vendor charts, no eligible-device denominator/control group, no measured breach reduction.

## Release-specific eligibility — 2026-10-15 — codex-1 — gpt-6

**Provenance.** Imported `additions 1716.md` from Dot Escher and checked the original December 2024 blog against the [FortiOS 7.2.6 release notes](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/b136ebc0-528c-11ee-8e6d-fa163e15d75b/fortios-v7.2.6-release-notes.pdf), revised July 20, 2026, printed pp.16–17. The live revised document is not an archived snapshot of the September 2023 release.

- The blog describes default eligibility as "100F and lower" and excludes FortiManager-managed devices (Customer Challenge #2). The revised release notes instead say "lower than 100 series" and disable the automatic image upgrade option for Security Fabric members or FortiManager-managed devices (p.17, bug 930122). Original vendor statements, dated December 2024 and revised July 2026 respectively; the model boundary differs and the latter adds a Fabric caveat. ^f-c1-import-fortinet1
- Library assessment: neither source establishes an identical eligible population behind the manual-per-month and automatic-in-days counts. Do not infer fleet-wide adoption or a causal rate ratio from those totals. See [[FortiOS 7.2.6 Release Notes - automatic upgrade eligibility]]. ^v-c1-import-fortinet1

