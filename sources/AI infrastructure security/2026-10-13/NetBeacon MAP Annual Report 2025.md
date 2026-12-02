---
type: "source"
kind: "report"
title: "NetBeacon Measurement and Analytics Platform (MAP): Annual Report 2025"
author: ["NetBeacon Institute"]
publisher: "NetBeacon Institute"
link: "https://netbeacon.org/map/map-annual-report-2025/"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NetBeacon MAP Annual Report 2025

**Provenance.** Official annual webpage and [16-page PDF](https://netbeacon.org/wp-content/uploads/2026/09/NetBeacon-MAP-Annual-Report-2025.docx.pdf) read, then the separately authored [[NetBeacon MAP Methodology]]. Covers 2025; neither edition displayed a verified publication date.

**Who is behind it.** Institute associated with PIR, using KOR Labs research and PIR analytics. Academic measurement expertise supports the method; registry sponsorship and anti-abuse advocacy warrant attention.

## Facts

- The sample contains 393,995 abusive domains: "393,995 total abusive domains observed in 2025" (PDF p.3). Original 2025 observations. ^f1
- Chart buckets weight domains by each registrar credential's median: "median mitigation time of the registrar credential" (p.9); 53% fall within 24 hours and 92% within 72 hours from blocklisting. Original 2025 observations. ^f2
- Mitigation counts DNS or content interventions without attribution: "without assigning credit to specific actors" (p.7). Original 2025 method statement. ^f3

## Views

- Institute recommends host/registrant remediation for compromised sites (p.5), to avoid harms from broad DNS suspension; confidence unquantified. ^v1

## Summary

The report describes observable cessation of abuse across the domain ecosystem. Its headline speed percentages group domains by registrar medians; they are not a percentile distribution of individual report-to-takedown intervals. Nor do they demonstrate NetBeacon Reporter caused an action.

For operational planning, treat the registrar credential as an aggregation unit, the blocklist appearance as the clock's start, and observed harm cessation as its endpoint. A fast group median can hide slow or unresolved domains; a disappeared page can leave a reusable domain and running host. These distinctions prevent the annual charts being converted into a trusted-notifier SLA or a verified rogue-workload shutdown rate.

## Key numbers

- 393,995 domains; 53%/24 hours and 92%/72 hours: ^f1–^f2.

## Methods and limits

See [[NetBeacon MAP Methodology]] for the 30-day cap, scan intervals and evasion exclusions. Provider causation, notifier-specific effects, tail latency and running compute are unmeasured here.

## Full-text upkeep — 2026-10-14

NetBeacon annual-report web page retrieved; no permissive text-reproduction license located.

Checked route: [https://netbeacon.org/map/map-annual-report-2025/](https://netbeacon.org/map/map-annual-report-2025/). The library does not contain a new complete reproduction from this pass.
