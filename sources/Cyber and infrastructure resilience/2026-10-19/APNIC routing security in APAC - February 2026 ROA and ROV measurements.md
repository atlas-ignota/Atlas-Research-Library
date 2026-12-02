---
type: source
kind: post
title: "Routing security in APAC: Trends from the APNIC region"
author: ["Hermoso, Sheryl"]
issued: 2026-03-24
publisher: "APNIC Blog"
link: "https://blog.apnic.net/2026/03/24/routing-security-in-apac-trends-from-the-apnic-region/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Routing security in APAC: Trends from the APNIC region

**Provenance.** APNIC's regional update, found through current adoption searches. Read the complete article. Figures identify February 2026 snapshots; the opening's APRICOT 2025 reference conflicts with the 2026 title/tags and captions, so preserve the caption dates.

**Who is behind it.** Sheryl Hermoso, with Awal Haolader credited as contributor; APNIC staff analysis supporting deployment outreach.

## Facts
- Global IPv4 routes were "60.3%" valid, "37.7%" not found and "2.0%" invalid; IPv6 was "60.9%" valid (Global milestone; Figures 1–2). As of February 2026; APNIC's measurement presentation. These are route-validation shares. ^f1
- The separately reported global filtering measure was "26.6% of vantage points" (ROV remains the bottleneck). As of the February 2026 presentation; repeats APNIC Labs' [user/path experiment](https://blog.apnic.net/2023/11/09/how-we-measure-rpki-roa-signing-and-route-origination-validation/), read in this run. It is not 26.6% of all networks. ^f2

## Views
- Hermoso recommends staged filtering rollout and synchronized origin-AS records, citing operational concern about unintended drops (Practical guidance). ^v1

## Summary
The update contrasts rising ROA coverage with weaker measured filtering protection. It argues for operational follow-through after authorization publication. Its regional comparisons do not use traffic-weighted security coverage.

## Key numbers
- February 2026: IPv4 valid 60.3%; IPv6 valid 60.9%; measured filtering protection 26.6% (f1–f2).

## Methods and limits
Values were checked in prose and figure captions; regional tables were not transcribed. APNIC Labs attribution limitations apply. This snapshot and Cloudflare's December 2025 figures differ in date and collection method.
