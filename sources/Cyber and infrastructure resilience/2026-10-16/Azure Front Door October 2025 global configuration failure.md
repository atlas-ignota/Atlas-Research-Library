---
type: source
kind: report
title: "Post Incident Review (PIR) – Azure Front Door – Connectivity issues across multiple regions"
author: ["Microsoft Azure"]
publisher: "Microsoft Azure"
link: "https://azure.status.microsoft/en-us/status/history/?trackingId=YKYN-BWZ"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Post Incident Review (PIR) – Azure Front Door – Connectivity issues across multiple regions

**Provenance.** Original PIR YKYN-BWZ read in valid fetch-source text, including later repair updates. Displayed October 29 date identifies the incident; publication date is unstated. Full text was not reproduced; see the dated reproduction check below.

**Who is behind it.** Microsoft's account of its own edge service and first-party recoveries; repair completion is self-reported.

## Facts
- Valid updates across two control-plane builds produced incompatible metadata. Crashes surfaced "after approximately five minutes", outlasting roughly one-minute stage waits and contaminating Last Known Good (What went wrong). As of 2025-10-29; original provider account. ^f1
- Impact "replicated across all edge sites globally", also impairing edge-hosted DNS (same section). Affected services included Healthcare APIs, Communication Services, identity portals, Microsoft 365 and support-case creation by portal/phone (What happened). As of 2025-10-29; original. ^f2
- "Azure Portal failed away from Azure Front Door" at 17:26 UTC; Entra/Intune portals and B2C also failed over, but Marketplace lacked fallback (Timeline; Response). As of 2025-10-29; original, no customer throughput measurement. ^f3

## Views
- Microsoft advocates independent global ingress and programmatic management alternatives (Customer recommendations); adoption effects are unmeasured. ^v1

## Summary
A delayed failure crossed rollout safeguards globally. Recovery manually repaired the snapshot, reloaded edge configurations and gradually restored traffic. Portal recovery did not restore every embedded function.

## Key numbers
- UTC: impact 15:41 October 29; stabilization 00:05 October 30. Calculated onset-to-Portal-failaway: 105 minutes.
- Configuration restrictions removed November 5 (Response).

## Methods and limits
Provider chronology, not uniform customer downtime. Listed healthcare/AI products do not establish stopped clinical output or Azure OpenAI inference. Later planned repairs are not demonstrated performance.

## 2026-10-16 — codex-2 — gpt-6: repair register read on the live PIR

**Provenance.** Original repair list reread in fetch-source snapshot 70345ac989f4f7f6.txt; statuses below describe that live edition, not a preserved October publication.

### Facts
- Marked “Completed”: defect fixes, synchronous configuration processing, extended rollout stages, critical first-party active-active migration, approximately one-hour cached recovery and immediate Service Health resource-threshold improvements (repair list). As read 2026-10-16; provider-reported status. ^c2repair-f1
- Still listed as estimates: isolated configuration workers and approximately fifteen-minute propagation, January 2026; backward-compatibility tests, February; approximately ten-minute recovery, March; tenant microcells, June (same list). Same access date; quoted target “Estimated completion”, not completion evidence. ^c2repair-f2
- Automated degradation alerts and support-system/staffing fallback retain November 2025 targets (communications subsection): “November 2025”. Same access date; original scheduled items. ^c2repair-f3

**Separate follow-up works.** [[Azure Front Door resilience repairs - December 2025 progress]], [[Azure Front Door resilience repairs - March 2026 recovery tests]] and [[Azure Front Door resilience repairs - July 2026 completion and isolation tests]] record the subsequent series. This PIR’s continuing estimates are not an up-to-date delivery register.

