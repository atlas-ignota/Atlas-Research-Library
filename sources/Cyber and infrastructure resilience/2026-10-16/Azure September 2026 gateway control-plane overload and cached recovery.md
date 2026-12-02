---
type: source
kind: report
title: "Post Incident Review (PIR) – Network Connectivity – Gateway service degradation in multiple regions"
author: ["Microsoft Azure"]
publisher: "Microsoft Azure"
link: "https://azure.status.microsoft/en-us/status/history/?trackingId=7Q30-010"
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

# Post Incident Review (PIR) – Network Connectivity – Gateway service degradation in multiple regions

**Provenance.** Complete original PIR read on Azure’s status page; found in current history. September 30 dates the incident, not publication.

**Who is behind it.** Microsoft describes its own gateway control plane and recovery; no independent validation.

## Facts
- Resumed gateway updates and slower configuration operations overloaded a “shared regional networking control plane service” (What went wrong). As of incident 2026-09-30; original provider account. ^f1
- Premature healthy signals allowed both redundant gateway instances to need unavailable configuration. They restored connectivity using “locally stored last known good” configurations after approximately thirty minutes of failed retrieval (same section). Same date; provider-reported fallback. ^f2
- Performance rollback is “Completed”; staged-resumption repairs target October 2026, health checks/scaling March 2027, throttling June 2027 (repairs). As read 2026-10-16; provider status. ^f3

## Views
- Microsoft proposes controlling resumed deployment bursts and protecting critical control-plane processing from load (repairs). Prospective. ^v1

## Summary
Management operations failed across networking products and regions; some ExpressRoute gateways lost connectivity. The review records fallback success for those gateways alongside continuing control-plane impairment.

## Key numbers
- Overall window: September 30, 20:30–October 1, 02:15 UTC; fallback delay approximately thirty minutes (f2).

## Methods and limits
Distinct gateway service; no claim that AFD’s repaired configuration path failed or was exercised.
