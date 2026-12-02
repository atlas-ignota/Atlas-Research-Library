---
type: source
kind: report
title: "Post Incident Review (PIR) – Network connectivity – Issues accessing resources in West US"
author: ["Microsoft Azure"]
publisher: "Microsoft Azure"
link: "https://azure.status.microsoft/en-us/status/history/?trackingId=ZJV6-SGG"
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

# Post Incident Review (PIR) – Network connectivity – Issues accessing resources in West US

**Provenance.** Complete original PIR read in fetch-source text after July monitoring reports suggested Front Door. July 23 identifies the incident, not publication.

**Who is behind it.** Microsoft’s own incident review; internal attribution and repair status.

## Facts
- Maintenance scope expanded to every optical egress device at one datacenter; safety checks evaluated devices individually, missing aggregate disconnection: “all optical devices” (What went wrong). As of incident 2026-07-23; original. ^f1
- Automated rollback failed because it “depended on the same datacenter connectivity” it needed to restore (same section). Same date; provider account. ^f2
- Defect fixes, scan of existing requests and safety checks are marked “Completed”; stronger escalation/rollback remains targeted for October 2026 (repairs). As read 2026-10-16; provider status. ^f3

## Views
- Microsoft proposes earlier escalation after failed retries and rollback robust to degraded connectivity (repairs); effectiveness unmeasured here. ^v1

## Summary
The failure affected West US ingress/egress, while within-region traffic survived. Microsoft identifies optical-maintenance automation and recovery dependencies, rather than the October 2025 AFD configuration-processing defects.

## Key numbers
- July 23, UTC: impact 14:44–19:41; manual rollback began 17:45, completed 18:26 (timeline).

## Methods and limits
Provider chronology; adjacent shared-control/recovery mechanism, not evidence that AFD’s repaired path failed.
