---
type: source
kind: report
title: "AWS Nitro System API & Security Claims"
author: ["Redford, John","Kuan, Xiang Wen"]
issued: 2023-04-11
publisher: "NCC Group"
link: "https://www.nccgroup.com/media/dqmnbnhy/_ncc_group_aws_nitro_system_api_security_claims_report_2023-04-11_v10.pdf"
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

# AWS Nitro System API & Security Claims
**Provenance.** AWS-commissioned NCC architecture review; fetched/read, version 1.0. Full text unavailable: cover restricts copying "without NCC Group’s permission".

**Who is behind it.** Security consultancy paid by AWS; relied on AWS staff/design material.

## Facts

- Claim 6 is "Access to administrative APIs is always logged" (p.7). As of the 2022–2023 review; original assessment describes successful/failed authorization events in a Nitro-team CloudWatch stream. ^f1
- Method excludes "any hands-on testing or technical validation" (p.3). Same period; original limitation. Component implementations, general EC2 control plane and physical controls were out of scope. ^f2

## Views

- NCC found the architecture supports the claims, but could not attest implementation matches design (pp.3,7). ^v1

## Summary

An external reviewer assessed whether Nitro's design prevents provider access to guest content and unrecorded administration. This was not an experiment matching actual operator activity to logs, nor customer-visible log verification.

## Key numbers

- Seven security design claims; claim 6 concerns logging (pp.6–7).

## Methods and limits

Interviews, documents and screenshares; point-in-time design assurance. No operational completeness test.
