---
type: source
kind: report
title: "The Security Design of the AWS Nitro System"
author: ["Amazon Web Services"]
issued: 2024-02-15
publisher: "Amazon Web Services"
link: "https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.html"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Security Design of the AWS Nitro System

## Provenance
Official whitepaper, February 2024 revision of November 2022 work. Read components, passive communication, operator-access and notices sections in the [PDF](https://docs.aws.amazon.com/pdfs/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.pdf), also available as HTML chapters. Found through searches for independent management hardware.

## Who is behind it
AWS describes its own infrastructure. Contributors include J.D. Bean, Mark Ryland, Matthew S. Wilson, Colm MacCárthaigh and Benjamin Serebrin (p.33). Vendor architecture claims, not an independent compromise trial.

## Facts
- The security chip controls "physical reset pins", including CPU/BMC reset (Components, Nitro Security Chip at system boot or reset). As of February 2024; original design description. ^f1
- Bare-metal control uses a "private BMC connection" and the security chip (Passive communications design). Same edition; original description. ^f2
- Administrative APIs are "authenticated, authorized, logged, and audited" (No AWS operator access). Same edition; original vendor claim. ^f3

## Views
AWS argues physical separation, constrained interfaces and passive communication reduce escape paths. No quantified probability of surviving compromise is supplied. ^v1

## Summary
Nitro makes the host mainboard subordinate to an independently booted controller. The controller authenticates firmware before releasing CPU/BMC reset; the security chip mediates firmware writes. Host-side bare-metal privileges therefore need not confer controller authority.

## Key numbers
- Three principal components: Nitro Cards, Security Chip and Hypervisor (Components).

## Methods and limits
Architecture disclosure. The control plane and controller remain trusted. Host-to-controller isolation does not imply resilience after their compromise. [Nitro Isolation Engine Whitepaper](../2026-10-13/Nitro%20Isolation%20Engine%20Whitepaper.md) separately documents bounded formal verification.

## Reading — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Read the official PDF’s operator-access and change-management sections (printed pp.19 and 22) and Notices on October 17, 2026. This adds production-change authority to the existing hardware-control reading. AWS’s own February 2024 revision; no observed exception dataset.

### Additional facts

- AWS says all Nitro-related code and configuration changes receive “multi-party review and approval” (printed p.22, Change management). As of February 2024 revision; original provider claim. The stated process includes another engineering team member or stakeholder plus a Change Management Bar Raiser. ^c1-20261017-mpa-f1
- Mandatory automated quality/security checks “cannot be by-passed” (printed p.22). Same edition; original design claim. Signing keys are available only to the automated pipeline, which logs signing; staged deployment monitors anomalies and can roll back. No test of the non-bypassability claim was performed in this session. ^c1-20261017-mpa-f2
- There are “no general access capabilities on our production hardware”; rare debugging problems must be reproduced with a customer’s cooperation on dedicated non-production hardware (printed p.19, No AWS operator access). Same edition; original scope claim. It concerns the Nitro host/customer-data path, not all AWS control-plane authority. ^c1-20261017-mpa-f3

### Methods, limits and relevance

These claims constrain both the operator interface and the software that defines it. The document gives neither counts of emergency access nor a denominator for bypass. Do not generalize Nitro’s host-access claim to every AWS service, or read it as the absence of all maintenance actions. The Notices label the document informational and not a contractual assurance; they do not contain an explicit reproduction prohibition.
