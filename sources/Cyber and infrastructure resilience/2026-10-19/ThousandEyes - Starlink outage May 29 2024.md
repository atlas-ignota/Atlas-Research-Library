---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Satellite network outages and fallback dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Starlink Outage Analysis: May 29, 2024"
author: ["Villemez, Chris"]
issued: "2024-05-30"
publisher: "Cisco ThousandEyes"
link: "https://www.thousandeyes.com/blog/starlink-outage-analysis-may-29-2024"
tier: 2
---

# Starlink Outage Analysis: May 29, 2024

**Provenance.** Read the original analysis; visible substantive update is May 30, 2024, 2:00 PM PT, used as issued date because initial publication date is not displayed.

**Who is behind it.** Villemez is Lead Technical Marketing Engineer at a network-monitoring vendor. Direct telemetry supports observations; sales interests accompany interpretation.

## Facts

- On May 29, 2024 failure began at "approximately 1:25 AM (UTC)" (dated update). Original monitoring; affected monitored users in the US, Europe and Australia could not access the Internet. ^f1
- "By approximately 2:10 AM (UTC)" access was restored across monitored global regions (same update). Original monitoring, a 45-minute interval. ^f2
- ThousandEyes observed "no corresponding BGP changes" (same update). Original observation of public routing, not proof that all internal control services worked. ^f3

## Views

- The authors interpret DNS timeouts as inability to reach public resolvers, rather than demonstrated failure of those resolvers themselves. No operator-confirmed root cause supplied. ^v1

## Summary

This documents a prior global Internet-access failure while public route announcements remained stable.

## Key numbers

- Approximately 01:25–02:10 UTC, 45 minutes (^f1–f2).

## Methods and limits

External monitoring; no terminal census or named affected organization.
