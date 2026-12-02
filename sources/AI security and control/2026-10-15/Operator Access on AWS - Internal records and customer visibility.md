---
type: source
kind: webpage
title: "Operator Access on AWS"
author: ["Amazon Web Services"]
publisher: "AWS Trust Center"
link: "https://aws.amazon.com/trust-center/operator-access/"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Operator Access on AWS
**Provenance.** AWS Trust Center control description, fetched/read; no publication date shown.

**Who is behind it.** AWS's own security narrative and comparative marketing claims.

## Facts

- "all administrative operations are centrally logged and monitored" (Continuous monitoring controls). As of 2026-10-15; original provider claim. AWS describes individual-human attribution, off-host aggregation, failed-agent alerts and network/bastion monitoring. ^f1
- Customer visibility is specified for "'on behalf of' service operations" and dedicated support-role use in CloudTrail (Least privilege model; Handling customer support requests). Same date; original. The page does not promise customers its entire internal operator journal. ^f2
- Access control and monitoring are "operated by separate teams" (Checks and balances). Same date; original organizational claim. ^f3

## Views

- AWS argues layered controls prevent undetected operator activity; no independent completeness experiment is supplied. ^v1

## Reading — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Reread the complete substantive AWS Trust Center page at its existing canonical URL, using the October 17, 2026 fetch. Focus here is operator approval, not customer CloudTrail visibility. Provider design claims; no independent compliance sample or emergency-use dataset supplied.

### Additional facts

- AWS says secure operator interfaces use short-lived credentials and “enforce multi-person approval for sensitive operations” (Continuous monitoring controls). As read October 17, 2026; original provider process claim. The page does not enumerate every sensitive operation or give an approval-compliance denominator. ^c1-20261017-mpa-f1
- It names “multi-party approvals” alongside immutable logs, separation of duties, contingent authorization and hands-off tooling (Defense-in-depth security measures). Same reading date; original architectural claim, not a count of approvals or bypasses. ^c1-20261017-mpa-f2

### Scope and relevance

The wording is selective: approval of sensitive operations does not establish approval of every routine command. No emergency-use counts or rates are disclosed. The more specific Nitro change-management description is now augmented in [[The Security Design of the AWS Nitro System]]. This page describes current controls and cannot establish which controls governed the February 2017 S3 command. ^c1-20261017-mpa-v1
