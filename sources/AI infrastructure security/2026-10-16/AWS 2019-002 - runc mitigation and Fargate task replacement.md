---
type: source
kind: report
title: "Container Security Issue (CVE-2019-5736)"
author: ["Amazon Web Services"]
issued: 2019-02-13
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/security/security-bulletins/AWS-2019-002/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Container Security Issue (CVE-2019-5736)

## Provenance

Provider security bulletin read around Amazon Linux/ECS/Fargate and update responsibilities. The retrieved edition is timestamped 13 February 2019 9 PM PST; this is a mutable bulletin snapshot, not proof that every present paragraph existed on that date.

## Who is behind it

AWS’s own service remediation account. Authoritative for its stated customer actions and rollout schedule, but not independently audited coverage of its fleet.

## Facts

- Fargate published a patched platform version 1.3 and required replacement of existing tasks rather than relying only on a component update. Exact source text: "terminate existing tasks, and re-launch" (AWS Fargate). As of 2019-02-13; original source statement, not independently reproduced. ^f1

- The bulletin scheduled patched older platform versions by 15 March. Exact source text: "by March 15th, 2019" (AWS Fargate). As of 2019-02-13; original source statement, not independently reproduced. ^f2

- It scheduled retirement of all tasks not upgraded to patched versions by 19 April. Exact source text: "will be retired by April 19th, 2019" (AWS Fargate). As of 2019-02-13; original source statement, not independently reproduced. ^f3

## Views

- AWS recommends customers redeploy tasks and update managed-container host images. The scheduled retirement is a provider policy, not evidence in this document that the fleet transition completed. ^v1

## Summary

This bulletin makes a useful distinction between a patch being available and existing workloads no longer depending on old runtime processes. It supplies a provider deployment schedule and identifies when customers must replace running tasks. Different products have different update paths, so a general statement that AWS had a patch must not be applied to all customer-managed machines or all already-running tasks. The source does not disclose exploit awards or prove that exploitation was noticed at runtime.

## Key numbers

Patched Fargate platform 1.3; older 1.0.0/1.1.0/1.2.0 updates scheduled by 15 March; unpatched-task retirement deadline 19 April (Fargate section).

## Methods and limits

This is a planned and provider-stated remediation record. No completed-task denominator, installation audit, original-report date, individual bounty or incident-detection clock. Do not calculate a uniform fleet fix duration from the bulletin’s current header.
