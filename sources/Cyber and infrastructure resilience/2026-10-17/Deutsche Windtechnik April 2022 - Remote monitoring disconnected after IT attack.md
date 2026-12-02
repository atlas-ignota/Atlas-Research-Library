---
type: source
kind: post
title: "Cyber attack on Deutsche Windtechnik"
author: ["Deutsche Windtechnik"]
issued: 2022-04-22
publisher: "Deutsche Windtechnik"
link: "https://www.deutsche-windtechnik.com/nl/news/news/detail/cyber-attack-on-deutsche-windtechnik/"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyber attack on Deutsche Windtechnik

**Provenance.** Original English company incident update on its Netherlands site. Parallel reader fetched it; primary agent read the dated incident and recovery paragraphs. Found by tracing wind-service incident reports backward to the operator.

**Who is behind it.** Independent wind-maintenance contractor describing its own breach, recovery and customer reassurance. No underlying forensic report or independent confirmation is published here.

## Facts

- IT systems were targeted overnight April 11–12, 2022; the exact onset is given as "the night between April 11 and 12" (opening). Original company account, published 2022-04-22. ^f1
- It deliberately disconnected remote-data-monitoring links "for security reasons" and restored them "after 1-2 days" (opening). Original company account, 2022-04-22; disconnection/restoration concerns monitoring connectivity. ^f2
- Operational maintenance resumed on April 14 with "minor restrictions" (opening). Original company status, 2022-04-22; a distinct endpoint from monitoring restoration. ^f3

## Views

- Deutsche Windtechnik says turbines suffered no damage or danger and calls the attack targeted/professional after forensic work. These are its assessments, without published supporting tests. ^v1

## Summary

The contractor's central IT incident caused a deliberate interruption of customer remote-monitoring service. This differs from an attacker demonstrably manipulating turbines. Monitoring recovery and restoration of ordinary maintenance are separately dated; the update still describes incomplete restoration of some corporate communications.

## Key numbers

- One to two days to reactivate monitoring links; maintenance resumed April 14 (f2–f3).
- No affected-turbine count given.

## Methods and limits

No setpoint, firmware, protection-setting or other remote-write privilege is documented. Neither customer session approval nor the number of customers sharing a trust domain is disclosed. Do not import fleet totals from later marketing into this incident's affected population.
