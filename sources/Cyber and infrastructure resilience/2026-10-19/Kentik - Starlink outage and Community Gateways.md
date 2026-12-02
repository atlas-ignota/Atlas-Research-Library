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
title: "The Starlink Outage and Its Impact on Community Gateways"
author: ["Madory, Doug"]
issued: "2025-08-18"
publisher: "Kentik"
link: "https://www.kentik.com/blog/the-starlink-outage-and-its-impact-on-community-gateways/"
tier: 1
---

# The Starlink Outage and Its Impact on Community Gateways

**Provenance.** Read original NetFlow/BGP analysis and linked-customer discussion via fetch-source.

**Who is behind it.** Kentik's Director of Internet Analysis; primary telemetry from a monitoring vendor.

## Facts

- July 24, 2025 aggregate traffic fell at "19:13 UTC", beginning recovery at "21:28 UTC" (opening analysis). Original NetFlow; first return, not completed recovery. ^f1
- Nauru's Cenpac Net prefix disappeared at 19:18 and "returned at 20:02 UTC"; IODA BGP/active measurements fell to zero for approximately the first 40 minutes (Impact on Community Gateways). Original analysis of route visibility. ^f2
- CNT's Galápagos service could "revert to SES’s O3b service" during the outage (same section). Original BGP interpretation; O3b had been primary before July 19. ^f3

## Views

- Madory infers Kiribati's Speedcast transit concealed a Starlink dependency; simultaneous prefix loss supports, but does not prove, that identification. ^v1

## Summary

The outage affected downstream transit customers as well as individual dishes. Most Starlink routes remained announced, so surviving BGP visibility did not establish working service.

## Key numbers

- First traffic return after 2 hours 15 minutes; Cenpac route absence 44 minutes (^f1–f2).

## Methods and limits

Aggregate NetFlow, BGP and IODA; no individual-user census.
