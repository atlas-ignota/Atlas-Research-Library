---
type: "source"
kind: "report"
title: "Operational matters - T2-Coordination Group, 26 June 2025"
author: ["Jucevicius, Gedas"]
issued: "2025-06-26"
publisher: "European Central Bank"
link: "https://www.ecb.europa.eu/paym/groups/shared/docs/7983c-2025-06-26-t2-cg-item-3.1-a-regular-reporting-on-operational-matters.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Operational matters - T2-Coordination Group, 26 June 2025

**Provenance.** Seven-slide ECB operational presentation, found while checking the later post-mortem's durations. Read all slides in the actual helper PDF text. The June presentation and November post-mortem are separate works.

**Who is behind it.** Gedas Jucevicius, ECB Directorate General Market Infrastructure and Payments / Market Infrastructure Management Division (title slide). Original operator briefing to its coordination group, not an independent investigation; both dates and broad resilience claims may favour the operator's account.

## Facts

- For 27 February 2025 the presentation separately records slowed T2 traffic at "10:15–11:45" and complete settlement interruption at "11:45–18:10" (slide 4). Original operator timeline. The entire stated T2 disruption was 10:15-18:10, rather than ten hours. ^f1
- ECONS II was activated at "11:49" for very critical payments; failover was initiated at "15:39" and completed at "18:10" (slide 4). As of 27 February 2025; original operator account. November's post-mortem instead says recovery began 15:35 and locates the secondary site within the production region; the June slide calls it inter-region. Preserve that difference. ^f2
- The later 5 May 2025 event has complete settlement interruption "12:36 - 14:29" and broader duration "12:32 – 14:29" (slide 6). Original operator record; do not substitute that under-two-hour event for the February outage. ^f3

## Views

- The ECB proposes improved hardware isolation, storage monitoring and precautionary failover checks after February's hardware failure (slide 4). It frames the post-mortem around diagnostic delay, failed built-in resilience and improvements to contingency/communication (slide 5). No quantified confidence is given. ^v1

## Summary

This briefing supplies unusually useful operational endpoint distinctions. It separates ninety minutes of degraded T2 traffic from six hours and twenty-five minutes of complete settlement interruption on 27 February. Together they span seven hours and fifty-five minutes. The contingency facility opened shortly after the complete interruption began, but its activation was for selected very critical payments and does not mean normal settlement was restored.

The slide's failover-start time and regional description differ from the later detailed post-mortem. The later account should be consulted for the recovery decision process, and the discrepancy retained rather than combined into an invented precise timeline. Both sources place ordinary resumption after 18:00. Their detailed chronology conflicts with the later report's headline assignment of ten hours to T2.

The presentation also records another hardware failure on 5 May with a much shorter interruption. That is a separate event. Its recovery performance cannot establish that February met the target. **Two-hour result for February:** both the complete-interruption interval and the broader degradation interval exceed two hours; this is arithmetic from the operator's endpoints, not a formal regulatory finding. Recommendations and the June publication plan show what the operator intended to do, rather than evidence that every measure was implemented.

## Key numbers

- February T2: degradation 10:15-11:45; complete settlement interruption 11:45-18:10; wider duration 7h55m (calculated), slide 4.
- May T2: wider duration 12:32-14:29, a separate incident, slide 6.

## Methods and limits

- Brief operational slides, with no transaction-level data. Quoted times are in slide text, not table-cell inferences. Failure of the two-hour benchmark is an elapsed-time comparison, not an assessed legal breach.
