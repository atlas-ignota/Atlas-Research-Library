---
type: source
kind: post
title: "OT Network Security Threats: Industrial Routers Under Attack"
author: ["Forescout Research - Vedere Labs"]
issued: 2025-12-11
publisher: "Forescout"
link: "https://www.forescout.com/blog/ot-network-security-threats-industrial-routers-under-attack/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Utility deception deployments and operating capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OT Network Security Threats: Industrial Routers Under Attack

**Provenance.** Original Adversary Engagement Environment analysis; read statistics and Chaya_005 analysis. HTML dates publication December 11, 2025 and modification March 31, 2026. Same fleet as the TwoNet case, a different analytical work.

**Who is behind it.** Forescout's vendor research team observes its own exposed hardware. This supports precise capture claims but gives a selected fleet and commercial publication incentives.

## Facts

- The sample comprised "these 11 devices" over 90 days (Overall Statistics), receiving over 60 million IDS-flagged requests. Original measurement; 97% were SNMP before filtering. Removing SNMP left roughly 3.5 million events; the two-thirds perimeter share then excludes comparator assets as well. ^f1
- For Chaya_005, "Only on the first cluster, the attackers were successful with an exploit" (Pivoting). Original observation: Sierra Wireless CVE-2018-4063 in January 2024; later signatures extended into December 2025. ^f2

## Views

- Forescout interprets Chaya_005 as reconnaissance/capability testing, with uncertain actor identity, rather than confidently assigning a botnet. It reports no later successful exploitation in that cluster (Summary Assessment). ^v1

## Summary

The fleet mixed four OT-perimeter devices, four exposed OT assets and three comparators. After removing SNMP, roughly 3.5 million events remained. Perimeter devices received about two thirds of the OT-only filtered requests. Most attempted exploits did not match the actual target.

## Key numbers

- 11 devices / 90 days: Overall Statistics.
- ~3.5m events after filtering; two-thirds perimeter share excludes both SNMP and comparator assets.

## Methods and limits

Do not generalize the device share to all infrastructure or interpret requests as victims. Chaya_005 is a newly named observed cluster, not proof these exploitation techniques were first seen anywhere. No AI attribution, production utility protection result, budget or complete network lifetime is published.
