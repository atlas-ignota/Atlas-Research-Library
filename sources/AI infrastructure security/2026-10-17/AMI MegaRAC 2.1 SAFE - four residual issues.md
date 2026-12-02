---
type: source
kind: report
title: "AMI MegaRAC Community Edition 2.1-dev — OCP S.A.F.E. Short-Form Report"
author: ["Tetrel Security Inc."]
issued: 2025-10-09
publisher: "Open Compute Project"
link: "https://github.com/opencomputeproject/OCP-Security-SAFE/blob/main/Reports/AMI/2025/MegaRAC%20Community%20Edition/2025-10-10_AMI-US-Holdings-Inc_AMI-2025-(OpenBMC-v21)_Final-Report.json"
report-number: "OCP SAFE SFR 2.0; CE-AMI202510"
accessed: 2026-10-17
license: "MIT"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AMI MegaRAC Community Edition 2.1-dev — OCP S.A.F.E. Short-Form Report

**Provenance.** Read original JSON audit/device fields and all four issue descriptions; large source manifest not substantively reviewed. Frontmatter uses recorded completion date; repository filename separately carries October 10, 2025.

**Who is behind it.** Tetrel Security reviewed AMI firmware; vendor participates in publication. Public short form omits the detailed assessment.

## Facts
- Audit says "Whitebox Review", Scope 1, completed October 9, 2025, report 2.0; device version 2.1-dev/tag CE-AMI202510 (audit/device fields). Original report metadata. ^f1
- Four remaining issues: IPMI password/key management 4.5, pervasive root privileges 1.8, services cryptography 4.5, disabled virtual-media certificate verification 1.8, all CVSS4.0 (issues array). Quote: "Nearly all processes on the system run as the `root` user." Original findings, October 2025. ^f2

## Views
- Reviewer ties key-management improvements to OEM hardware integration and recommends deployment precautions (issue descriptions); no confidence interval. ^v1

## Summary
Findings concern firmware privilege, secret protection and certificate checks. [[OCP SAFE framework - final findings and review scope]] explains residual reporting.

## Key numbers
- Four listed findings; CVSS4.0 scores above, matched directly to JSON objects.

## Methods and limits
- These are vulnerabilities, not evidence of malicious pre-delivery alteration. No implant size, tested-board count or inspection recall.
- [[AMI MegaRAC 3.1 SAFE - scoped empty issue list]] is a distinct later release, not an issue-by-issue remediation record.
