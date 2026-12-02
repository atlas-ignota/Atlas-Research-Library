---
type: source
kind: post
title: "Retrospective: 10/20/25 AWS Outage - Impact and Coinbase Next Steps"
author: ["Coinbase"]
issued: 2025-11-13
publisher: "Coinbase"
link: "https://www.coinbase.com/en-gb/blog/Retrospective-AWS-Outage-Impact-and-Coinbase-Next-Steps"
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

# Retrospective: 10/20/25 AWS Outage - Impact and Coinbase Next Steps

**Provenance.** Original engineering retrospective read on the publisher's web page after fetch-source returned 403. Found through financial-customer outage search.

**Who is behind it.** Coinbase describes its own financial platform's continuity and engineering response. No transaction/customer denominator; institutional incentive to reassure users.

## Facts
- Login and trading sometimes failed; "Transfers, withdrawals, and deposits were delayed or failed." Staking, onboarding, data and crypto send/receive were also affected (Impact). As of 2025-10-20; original customer account. ^f1
- EC2/ENI provisioning problems blocked scaling; failed AWS support and affected vendors hampered diagnosis/communications (Cascading Failures). Engineers mitigated by "manually assigning our fixed capacity pool" alongside rerouting/load shedding (Resolution). As of 2025-10-20; original. ^f2

## Views
- Coinbase says it is reviewing regional deployment strategy; this is future resilience work, not proof that this event demonstrated regional migration (Resolution). ^v1

## Summary
Shared supplier failures affected the financial product and the tools/capacity needed to recover it. Engineers allocated existing capacity and reduced noncritical demand; final recovery depended on upstream network-state repairs. Rerouting alone does not identify a destination region or provider.

## Key numbers
- Aggregate degraded performance: 3h17m (TL;DR).
- ET: engineers paged 03:08; all services restored 18:45 (Resolution). This response interval is not continuous universal downtime.

## Methods and limits
Customer retrospective, not raw transactions. No payment-volume loss, retail-bank coverage or measured cross-provider failover. Regional AWS causation repeats the supplier account; Coinbase's own impact and mitigations are original evidence.
