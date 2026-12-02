---
type: "source"
kind: "webpage"
title: "Processor Speculative Execution Research Disclosure"
author: ["Amazon Web Services"]
issued: "2018-01-03"
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/security/security-bulletins/AWS-2018-013/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
report-number: "AWS-2018-013"
status: "unreviewed"
standing: "noncanonical"
---

# Processor Speculative Execution Research Disclosure

**Provenance.** Read original [v1](https://aws.amazon.com/security/security-bulletins/AWS-2018-013/v1/), [v2](https://aws.amazon.com/security/security-bulletins/AWS-2018-013/v2/), [v3](https://aws.amazon.com/security/security-bulletins/AWS-2018-013/v3/), [v4](https://aws.amazon.com/security/security-bulletins/AWS-2018-013/v4/) and current March 5 revision. These are versions of one bulletin. v2's header prints 2017/01/04, apparently a year typo; do not silently use it as a precise 2018 completion timestamp.

**Who is behind it.** AWS reports its own deployment; customer/server inventories and independent verification are absent.

## Facts
- Disclosure-day v1, January 3 at 14:45 PST, said all except a "small single-digit percentage" of EC2 instances were protected (opening). As of that timestamp; original fleet-status claim, not evidence the same share was protected before disclosure. ^f1
- v3, January 5 at 13:30 PST, claimed "All instances across the Amazon EC2 fleet" were protected from the listed threats from other instances (Amazon EC2). Original statement; no absolute instance count. v2 already made the claim, with the ambiguous date header above. ^f2
- Existing Amazon Linux instances required an update and "a reboot is required" for it to take effect (Amazon Linux AMI, v3). Original instructions; distinct from automatically patched provider infrastructure. ^f3

## Views
- AWS recommends guest updates for isolation inside an instance, even after the provider's cross-instance protections are complete. ^v1

## Summary
Version history prevents a later all-fleet claim from being backdated into the embargo. AWS reports near-complete deployment on disclosure day and complete cross-instance coverage shortly afterward; guest uptake is unmeasured.

## Key numbers
- Vague single-digit residual in v1; no global exposed-population denominator.

## Methods and limits
Provider status snapshots; threat-specific protection and later microcode changes require care. No exact pre-publication fraction or guest-installation distribution.
