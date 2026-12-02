---
type: "source"
kind: "article"
title: "25% or 6 to 4: The 11/6/23 Authentication Outage"
author: ["Smith, Mark"]
issued: "2023-11-15"
publisher: "Discord"
link: "https://discord.com/blog/authentication-outage"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# 25% or 6 to 4: The 11/6/23 Authentication Outage

**Provenance.** Imported from dot escher 2026-11-04/Discord Authentication Outage - Test Conditions and Recovery Readiness.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://discord.com/blog/authentication-outage).

**Who is behind it.** VP of Core Technology at Discord, stated in author bio This is a firsthand or vendor account with an interest in its reported outcome.

## Facts

- Discord reports the upgrade procedure did not verify that the restarted zone-b nodes had recovered a safe cache-hit rate; the earlier zonal downtime trial had given false confidence. Exact text: "given us false confidence that proceeding would be safe" (Outage narrative, list following the 10:52 AM start). As of incident 2023-11-06; published 2023-11-15; Original operator account. ^f1
- Once the script detached the disks, recovery of zone c required waiting approximately 45 minutes for new instances and RAID rebuild. Disabling typing events and read markers at 11:05 restored authentication to approximately 50% of users, a partial recovery. Exact text: "wait approximately 45 minutes to provision the new instances and rebuild the RAID array" (Recovery narrative after the list of contributing factors). As of 2023-11-06; Original operator account. ^f2

## Views

Discord attributes false confidence to its earlier zonal trial and describes follow-through needed in upgrade checks. These are the operator’s diagnosis and proposed improvements. ^v1

## Summary

Discord’s postmortem explains why a prior downtime trial failed to establish safe behavior during a later upgrade. The procedure proceeded without checking that restarted nodes had recovered enough cache hits; the earlier trial had provided confidence under different conditions. Once a later step detached disks, recovery depended on reprovisioning and rebuilding storage, creating an unavoidable delay within the chosen procedure. Disabling less important activity restored authentication for only part of the user population before normal activity returned. The account therefore separates a successful rehearsal, the conditions needed to proceed safely, partial service relief and complete service recovery. It is primary operator reporting rather than an independent reconstruction from logs. The source does not demonstrate that subsequent process changes were tested successfully, or establish an unauthorized-access event. Its value is the concrete link between overlooked recovery prerequisites and a larger outage during what appeared to be a familiar maintenance sequence.

Importer assessment: test conditions must cover recovery-state dependencies, not just steady-state redundancy. The operator reports doubled capacity and replaced disks, but improved detection and automated control remained work in progress. This account supplies no demonstrated later retest or current-readiness assurance.

## Key numbers

- Approximately 45 minutes to provision/rebuild storage; mitigation initially restores authentication to about 50% of users (recovery narrative).

## Methods and limits

Self-reported postmortem; charts and operational logs not independently audited. Later remediation readiness not measured.

## Full-text handling

Discord Authentication Outage - Test Conditions and Recovery Readiness - Full text
