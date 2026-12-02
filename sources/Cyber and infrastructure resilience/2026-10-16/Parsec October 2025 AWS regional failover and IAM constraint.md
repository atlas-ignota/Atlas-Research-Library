---
type: source
kind: report
title: "AWS Service Degradation Affecting Parsec"
author: ["Parsec","Unity"]
issued: 2025-10-20
publisher: "Unity Services Status"
link: "https://status.unity.com/incidents/323787"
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

# AWS Service Degradation Affecting Parsec

**Provenance.** Original incident history and November 7 postmortem read in valid fetch-source text.

**Who is behind it.** Remote-desktop provider assesses its own response. Its IAM explanation is its operational interpretation, not proof that every AWS customer faced the same failover constraint.

## Facts
- Initial IAM issues were described as "blocking any ability to login, auth, or failover"; later uncertainty discouraged migration (Key assessments). As of 2025-11-07; original customer account. ^f1
- Parsec initiated us-west-2 migration at 15:23 EDT; its live update reports "Failover mitigations were successful." (Summary; October 20 20:39 UTC update). As of 2025-10-20; original actual regional switch. ^f2
- Summary gives completion at 16:39 EDT; walkthrough gives connections "fully restored by 4:36pm EDT" (third incident). As of 2025-11-07; original, a three-minute endpoint discrepancy retained explicitly. ^f3

## Views
- Parsec proposes harder failover, component-level switching and reduced single points of failure (Planned mitigations); plans expressly remain subject to change. ^v1

## Summary
The provider delayed switching until confidence in shared identity improved. A successful migration later restored remote connections, with residual host/websocket cleanup.

## Key numbers
- First full outage 02:45–07:50 EDT; degraded service 09:49–13:05; final full outage began 13:35 (Summary).
- Migration execution 73 minutes to connections, or 76 minutes to summary completion; services began returning after approximately 20 minutes.

## Methods and limits
Self-reported times; no throughput or successful essential-sector task denominator. Summary's 8h9m full-outage total is distinct from the degraded window.
