---
type: source
kind: report
title: "AMI MegaRAC Community Edition 3.1 — OCP S.A.F.E. Short-Form Report"
author: ["Tetrel Security Inc."]
issued: 2026-08-21
publisher: "Open Compute Project"
link: "https://github.com/opencomputeproject/OCP-Security-SAFE/blob/main/Reports/AMI/2026/MegaRAC%20Community%20Edition/2026-09-28_AMI-US-Holdings-Inc_AMI-OneTree-31-Assessment_Final-Report.json"
report-number: "OCP SAFE SFR 1.0; CE-AMI202607.1"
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

# AMI MegaRAC Community Edition 3.1 — OCP S.A.F.E. Short-Form Report

**Provenance.** Read original JSON audit/device fields; manifest not substantively reviewed. Frontmatter uses completion date; repository filename separately carries September 28, 2026.

**Who is behind it.** Tetrel Security assessment of AMI firmware; vendor-controlled public reporting.

## Facts
- Method is "White-Box Review", Scope 1, completed August 21, 2026; report 1.0, firmware 3.1/tag CE-AMI202607.1 (audit/device fields). Original metadata. ^f1
- The public result is `"issues": []` (audit object). As of completion; original short form lists no residual issues. ^f2

## Views
- No narrative recommendation or confidence estimate is present in these fields. ^v1

## Summary
The output identifies a release and records an empty final issue list. It does not disclose all initial findings or explain each previous issue's disposition.

## Key numbers
- Zero listed final issues; one release/Scope 1.

## Methods and limits
- See [[OCP SAFE framework - final findings and review scope]] for remediation/retest and publication rules.
- Cannot infer zero initial vulnerabilities, resistance to physical implants, measured inspection sensitivity, or complete remediation of [[AMI MegaRAC 2.1 SAFE - four residual issues]] from this array alone.
