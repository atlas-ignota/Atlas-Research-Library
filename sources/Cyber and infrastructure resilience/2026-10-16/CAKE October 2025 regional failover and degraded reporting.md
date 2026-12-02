---
type: source
kind: report
title: "10/20/25 - AWS Outage"
author: ["Olliver, Jeff"]
issued: 2025-10-20
publisher: "CAKE Support"
link: "https://support.getcake.com/support/solutions/articles/13000114709-10-20-25-aws-outage"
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

# 10/20/25 - AWS Outage

**Provenance.** Original customer support RCA read in valid fetch-source text. Modification date shown; page gives no timezone for that header, while event times explicitly use PDT.

**Who is behind it.** Affiliate-marketing tracking/reporting vendor describes its own redundancy. No essential-sector operator, independent verification or raw request/capacity data.

## Facts
- At 07:07 PDT degraded Virginia tracking triggered DNS rerouting to healthy regions, "completing the failover within seconds"; tracking resumed (Impact on Services). As of 2025-10-20; original customer claim. ^f1
- Reporting UI/APIs still failed through primary-region Redshift. Workloads shifted at 08:46 PDT but were "slower than expected due to lack of cached data" (same section). As of 2025-10-20; original. ^f2

## Views
- CAKE expected cache warming to normalize performance while acknowledging cross-region latency and secondary load (Recovery); no quantified forecast/confidence. ^v1

## Summary
Automatic tracking recovery was not whole-product recovery. Reporting needed a later operator action and recovered with degraded performance. This is a concrete regional-failover example, with no evidence of a cloud-provider change.

## Key numbers
- Tracking response 07:07 PDT; reporting shift 08:46 PDT, 99 minutes later.
- Seconds-scale claim refers to tracking rerouting, not detection-to-full-service recovery.

## Methods and limits
No named secondary region, reporting migration duration, success rate or spare-capacity headroom. Earlier October 19 alarms predate AWS's documented onset and are not independently linked to that cause.
