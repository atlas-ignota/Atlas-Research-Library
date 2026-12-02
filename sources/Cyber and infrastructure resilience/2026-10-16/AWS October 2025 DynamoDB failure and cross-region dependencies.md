---
type: source
kind: report
title: "Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/message/101925/"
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

# Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region

**Provenance.** Original provider post-event review read in valid fetch-source text, found by incident-date search. No publication date shown. Full text was not reproduced; see the dated reproduction check below.

**Who is behind it.** AWS describes its own infrastructure, control dependencies and recovery; authoritative mechanism account, not an independent audit.

## Facts
- A delayed DNS Enactor overwrote newer state with an old plan; concurrent cleanup deleted that plan, producing an "incorrect empty DNS record" that automation could not repair (DynamoDB). As of 2025-10-20; original. ^f1
- DynamoDB loss expired EC2 management leases; retries caused "congestive collapse". Network backlogs then impaired new instances; false NLB health failures removed healthy multi-AZ capacity (EC2; NLB). As of 2025-10-20; original. ^f2
- Cross-region console authentication and Redshift IAM queries failed; other-region DynamoDB replicas accepted requests with replication lag (DynamoDB; Other AWS Services). Anchor: "customers in all AWS Regions" (Redshift). As of 2025-10-20; original. ^f3
- Support Center "successfully failed over to another region as designed", yet invalid account metadata still blocked cases (Other AWS Services). As of 2025-10-20; original, failed functional recovery despite migration. ^f4
- Connect calls suffered failed connections, failed outbound calls and lost prompts/routing/audio; "busy tones" reached callers (same section). As of 2025-10-20; original, no named emergency-service customer. ^f5

## Views
- AWS proposes bounded failover capacity removal, recovery-scale tests and queue-sensitive throttling (closing repairs); future effectiveness unmeasured. ^v1

## Summary
A regional DNS race propagated through shared control services and recovery queues; restored components did not immediately restore dependent functions.

## Key numbers
- PDT: main window 23:48 October 19–14:20 October 20; DynamoDB ended 02:40; some Redshift clusters recovered 04:05 October 21.
- NLB automatic failover disabled 09:36, re-enabled 14:09 (NLB).

## Methods and limits
Provider timings use different endpoints; the report contains some internal timing inconsistencies, including EC2 recovery wording. Existing pre-incident EC2 instances remained healthy. No uniform whole-region blackout, customer failover denominator, essential-sector losses or Bedrock inference result is established.

## 2026-10-16 — codex-2 — gpt-6: original repair commitments

**Provenance.** Closing repairs paragraph reread in complete fetch-source text, snapshot 6d963166c149aa86.txt.

### Facts
- AWS says it has “already disabled” DNS Planner/Enactor worldwide; correcting the race and guarding against incorrect DNS plans are conditions before re-enablement (closing paragraph). As read 2026-10-16; original provider status, no completion date for those fixes here. ^c2repair-f1

### Views
- AWS commits to NLB failover-velocity limits, an additional DWFM recovery-scale test suite, and queue-size-sensitive EC2 throttling (closing paragraph). These are promises in this review; no completed-test results are published here. ^c2repair-v1

**Separate follow-up work.** [[AWS DynamoDB October 2025 repairs - reInvent DAT453 slides]] records the later presentation’s inspected deployment slide. It is a separate work, with partial-access limits.

