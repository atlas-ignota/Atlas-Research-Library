---
type: source
kind: webpage
title: "Security FAQ - AMS Accelerate User Guide"
author: ["Amazon Web Services"]
publisher: "AWS Documentation"
link: "https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/security-access-faq.html"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security FAQ - AMS Accelerate User Guide
**Provenance.** Official FAQ, fetched/read. No publication date shown.

**Who is behind it.** AWS documents its managed-operations service; no external test supplied.

## Facts

- "All account access and the associated business need" are emitted to CloudTrail inside customer accounts (How does AMS track who access my accounts...?). As of 2026-10-15; original promise. ^f1
- Athena change records show "Who accessed your account", when, privileges, changes and reasons; OS logs offer further evidence (How do I track changes...?). Same date; original. ^f2
- Engineers can administer EC2 guests; access "isn't limited or restricted to the system volume" (EBS/EFS/FSx question). Same date; original limitation. ^f3

## Views

- AWS says customers can audit and inspect account accesses and it performs its own automated/manual reviews. ^v1

## Summary

AMS is a concrete customer-facing human-operator trail, with justifications and short-lived role/session access. Its scope is managed operations inside customer accounts. It does not expose every infrastructure employee action underlying AWS services.

## Key numbers

- No measured completeness rate.

## Methods and limits

FAQ only; no account output, audit sample or incident comparison obtained.
