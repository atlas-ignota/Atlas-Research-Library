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
title: "Starlink Outage Analysis: July 24, 2025"
author: ["Cisco ThousandEyes Internet Research Team"]
issued: "2025-07-24"
publisher: "Cisco ThousandEyes"
link: "https://www.thousandeyes.com/blog/starlink-outage-analysis-july-24-2025"
tier: 1
---

# Starlink Outage Analysis: July 24, 2025

**Provenance.** Original monitoring analysis, including July 24 updates and July 30 revision; read helper text.

**Who is behind it.** Network-monitoring vendor; direct telemetry, commercial interest in monitoring and redundancy.

## Facts

- Revised onset: "starting around 19:13 UTC" on July 24, 2025 (Outage Analysis); earlier update gives approximately 19:15. Original observations. ^f1
- Recovery began at "around 21:31 UTC"; most monitored locations recovered about 21:40; incident appeared "fully resolved" at 21:44 UTC (Previous Updates, 3:30 PM PDT). Original monitoring endpoints, not every terminal. ^f2
- Some satellite-connected terminals' "traffic could not route beyond it"—the ground infrastructure (What Happened). Original path observations. ^f3

## Views

- ThousandEyes infers centralized control-plane failure from simultaneous global onset, mixed failures and staggered recovery; not an independently inspected SpaceX root-cause report. ^v1

## Summary

Association failures, unusable onward routing and unstable paths coexisted. The authors recommend transport diversity and preparation for provider-wide failures. Their later explanation also cites [[PCMag - Starlink outage traced to network upgrade|reseller-message reporting]].

## Key numbers

- Onset 19:13–19:15; first recovery 21:31; most 21:40; apparent resolution 21:44 UTC (^f1–f2).

## Methods and limits

External monitoring; sample size undisclosed.
