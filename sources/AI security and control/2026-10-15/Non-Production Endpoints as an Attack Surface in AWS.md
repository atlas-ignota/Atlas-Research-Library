---
type: source
kind: post
title: "Non-Production Endpoints as an Attack Surface in AWS"
author: ["Frichette, Nick"]
issued: 2024-05-28
publisher: "Datadog Security Labs"
link: "https://securitylabs.datadoghq.com/articles/non-production-endpoints-as-an-attack-surface-in-aws/"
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

# Non-Production Endpoints as an Attack Surface in AWS
**Provenance.** Original disclosure, fetched/read. Byline says May 28; timeline says May 27 publication.

**Who is behind it.** Nick Frichette, Datadog staff security researcher; security-monitoring vendor with concrete comparisons.

## Facts

- Equivalent production/nonproduction Cost Explorer responses produced "only one event is logged (the one using the production endpoint)" (Accessing account-level information...). As of 2023 tests; original research. ^f1
- AWS's embedded response says "AWS has resolved all reported concerns" (The response from AWS). As of 2024-05-28; provider statement reproduced by researcher, not independently verified here. ^f2

## Views

- Frichette argues missing/obfuscated records impair detection and forensics, reasoning from demonstrated endpoint behavior. ^v1

## Summary

Researchers compared known API invocations, outputs and resulting CloudTrail records. A second example logged a downstream EC2 operation while omitting the invoked Route53 Resolver action. This falsified customer-facing capture completeness; it did not test human provider-access logs or investigate an actual breach.

## Key numbers

- Disclosure June 27 2023; specific fixes July 21 and August 7 (Disclosure timeline).

## Methods and limits

Controlled researcher calls, not provider operator activity. No current endpoint retest here; scope is historical examples.
