---
type: source
kind: post
title: Postmortem for Aurora Postgres Migration November 23 2022
author:
  - Pérez, Guillermo
issued: 2022-12-05
publisher: RevenueCat
link: https://www.revenuecat.com/blog/engineering/postmortem-aurora-postgres-migration
accessed: 2026-11-05
tier: 2
areas:
  - Cyber and infrastructure resilience
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Postmortem for Aurora Postgres Migration November 23 2022

## Provenance

RevenueCat engineering postmortem supplied by dot escher. Read failure/recovery sections and the original timeline. Page states publication 2022-12-05 and update 2024-06-06; linked AWS documentation and external posts were not separately read.

## Who is behind it

RevenueCat reports its own production migration incident. The operator has direct access to the event but also a reputational interest; its account supplies no independent customer-impact audit or full operational telemetry.

## Facts

- Resuming Apple webhooks made "overall recovery to suffer again" because slow queries persisted; temporarily blocking them improved recovery (Incoming Apple Webhook Requests). Restored traffic was not stable recovery. As of 2022-11-23 incident; article updated 2024-06-06. Original operator account; references to external database documentation were not independently checked. ^f1
- Sequence state was not replicated, causing uniqueness failures; dry-runs omitted write replay. Operators advanced affected sequences with a script (Duplicate Primary Keys). Quote: "Lack of testing writes". No completeness retest reported. As of 2022-11-23 incident; article updated 2024-06-06. Original operator account; references to external database documentation were not independently checked. ^f2
- Integration dispatches occurred without durable status updates. Webhooks were replayed defensively, but "Other integrations have not been replayed" because duplication risk remained (Integrations). Service availability does not establish effect reconciliation. As of 2022-11-23 incident; article updated 2024-06-06. Original operator account; references to external database documentation were not independently checked. ^f3
- "Rollback was considered", but never attempted (Rollback). Not an observed rollback failure. As of 2022-11-23 incident; article updated 2024-06-06. Original operator account; references to external database documentation were not independently checked. ^f4

## Views

- Pérez judges that rollback at the beginning would have been a better choice in retrospect (Rollback), while explaining uncertainty about load effects and the complexity of reversing replication. This is a counterfactual operator judgment, not an observed rollback experiment. ^v1

## Summary

RevenueCat describes a November 2022 migration from Aurora Postgres 10 to 14 that caused serious performance degradation, primarily attributed to missing database statistics. Several recovery paths then interacted. Accepting Apple webhooks renewed load from a particularly slow query and impaired recovery; temporarily blocking those requests helped. Dry-run testing had omitted write replay, so missing sequence-state replication also emerged as uniqueness errors after cutover. Operators advanced affected sequences with a prepared script.

The account identifies a separate reconciliation problem. Integration events were dispatched while the old database was read-only, preventing durable updates to dispatch status. Webhooks were replayed defensively, but other integrations were not, because replay could duplicate effects. Returning request traffic was therefore a different endpoint from restoring dependable knowledge of every external effect.

The timeline and impact prose also disagree about intermediate recovery. The timeline begins the outage at 09:34 UTC and places half-traffic recovery around 10:15–10:30; the impact sections start at 09:39 and place half traffic around 11:30. They agree on a later 13:07 traffic endpoint, while background jobs return at 13:33. These inconsistencies should remain visible rather than being compressed into a single duration or claim of complete reconciliation. Rollback was considered but not attempted.

## Key numbers

- Impact prose: 09:39–13:07 UTC; timeline onset: 09:34 UTC (Impact; Detailed Timeline).
- Half traffic: ~11:30 in Impact, ~10:15–10:30 in Detailed Timeline.
- Other jobs reportedly restored 13:33 UTC (Detailed Timeline), distinct from event reconciliation.

## Methods and limits

Operator self-report without raw logs or independent replication. Timeline and impact prose disagree on intermediate times. No customer-count denominator, complete integration reconciliation audit or recurrence-free follow-up is established. Updated date is not incident or first-publication date.
