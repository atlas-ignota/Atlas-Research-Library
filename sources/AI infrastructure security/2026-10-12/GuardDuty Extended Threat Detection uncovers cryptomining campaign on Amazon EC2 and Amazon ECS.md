---
type: source
kind: post
title: "GuardDuty Extended Threat Detection uncovers cryptomining campaign on Amazon EC2 and Amazon ECS"
author: ["Koeller, Kyle"]
issued: 2025-12-16
publisher: "AWS Security Blog"
link: "https://aws.amazon.com/blogs/security/cryptomining-campaign-targeting-amazon-ec2-and-amazon-ecs/"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GuardDuty Extended Threat Detection uncovers cryptomining campaign on Amazon EC2 and Amazon ECS

**Provenance.** Cloud-provider campaign report; read initial access, ECS/EC2 impact and persistence. Found by following coverage back to AWS. On 2026-10-12 the full-text pass corrected ^v1's section citation from "(Mitigation)" to "(Monitoring and remediation recommendations)", the post's actual section title. Full text: GuardDuty Extended Threat Detection uncovers cryptomining campaign on Amazon EC2 and Amazon ECS - Full text.

**Who is behind it.** Kyle Koeller at AWS; provider telemetry and GuardDuty product promotion. AWS attributes access to customer credentials rather than an AWS service vulnerability.

## Facts

- Campaign used "compromised IAM user credentials possessing admin-like privileges" (Initial access). Observed beginning November 2, 2025; original provider investigation. ^f1
- Attacks sometimes exceeded "50 ECS clusters in a single attack" (Amazon ECS impact). Same campaign; original observed scale, not GPU count. ^f2
- EC2 groups "Set to scale from 20 to 999 instances" and targeted GPU/ML families (Amazon EC2 impact). Same campaign; original requested configuration, not achieved allocation. ^f3

## Views

- AWS recommends temporary credentials, least privilege and monitoring (Monitoring and remediation recommendations). Mechanistic security advice; not measured prevention effectiveness. ^v1

## Summary

Privileged stolen credentials enabled resource creation in victim accounts. AWS describes 14 scaling groups and launch templates targeting both ordinary and accelerator instances, with termination protection complicating cleanup. Configuration limits are not fleet totals.

**Library interpretation.** This closes a mechanism gap that API-only evidence leaves open: some stolen identities can provision new workloads rather than merely call a hosted model. The account's existing quota and billing relationship then become relevant to theft. However, neither a large maximum size nor a requested desired capacity proves that cloud scheduling delivered that many machines. Permissions, quota, region and available hardware can still bind.

A rogue-weight scenario needs this broader provisioning authority or existing-host control. Model-invocation rights alone should not be assumed to confer it. For acquisition measurements, record successful allocations, actual GPU models and memory, boot and serving times, billed runtime and the exact provider response. Termination protection is an operational complication rather than proof of irrevocable control: the report does not measure how long it delayed authorized cleanup.

## Key numbers

- More than 50 ECS clusters in some attacks (^f2); 14 scaling groups; requested 20–999 range (^f3).

## Methods and limits

Provider detection and selected API events. No published achieved GPU fleet, GPU-hours, victim count or model-serving result.
