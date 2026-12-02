---
type: source
kind: post
title: "Alaska Airlines’ statement on Azure network availability issues"
author: ["Alaska Airlines"]
issued: 2025-10-29
publisher: "Alaska Air Group"
link: "https://news.alaskaair.com/on-the-record/alaska-airlines-statement-on-azure-network-availability-issues/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Alaska Airlines’ statement on Azure network availability issues

**Provenance.** Original airline statement with two October 29 updates, found through customer-impact search; valid fetch-source text read.

**Who is behind it.** The carrier reports its own and Hawaiian Airlines' service recovery. Reassurance to passengers is an institutional incentive; no raw incident metrics supplied.

## Facts
- Website/key-system disruption prevented some online check-in; passengers were directed to "see an agent" for boarding passes (10:15 Pacific update). As of 2025-10-29; original operator record. ^f1
- Teams could "stand up our backup infrastructure", allowing guests to "book and check-in for their flights online" while other services awaited Microsoft's recovery (15:50 Pacific update). As of 2025-10-29; original claimed restoration. ^f2

## Views
- No separate technical recommendation or forecast; the statement prioritizes minimizing operational disruption. ^v1

## Summary
This is a named transport operator's successful backup account for two concrete passenger functions, with airport-agent check-in offered during disruption. It establishes more than website downtime, but cannot identify a cross-region or cross-cloud switch.

## Key numbers
- Updates at 10:15 and 15:50 Pacific are 5 hours 35 minutes apart; this brackets reporting, not migration duration.
- The recovery update is 22:50 UTC, before Microsoft's 00:05 UTC final stabilization.

## Methods and limits
Backup provider, location, activation time, capacity and success rate are undisclosed. No claim here establishes cancelled flights, grounded aircraft or failed airport-agent check-in.
