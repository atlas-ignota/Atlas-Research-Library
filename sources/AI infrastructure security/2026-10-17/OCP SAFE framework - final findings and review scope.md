---
type: source
kind: standard
title: "Security Appraisal Framework and Enablement"
author: ["OCP Security Workgroup"]
issued: 2026
publisher: "Open Compute Project"
link: "https://github.com/opencomputeproject/OCP-Security-SAFE/blob/main/Documentation/framework.md"
accessed: 2026-10-17
license: "MIT"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Appraisal Framework and Enablement

**Provenance.** Read current framework revision 2.1 (history: June 2026) and companion [Review Scope](https://github.com/opencomputeproject/OCP-Security-SAFE/blob/main/Documentation/review_scope.md). Repository snapshots and MIT license retained. Full text: OCP SAFE framework - final findings and review scope - Full text.

**Who is behind it.** OCP industry workgroup; vendors commission approved review providers. A framework for shared assurance; vendor control of publication introduces selection limits.

## Facts
- The public short form contains final results: "after remediation and retesting" (“OCP Report Deliverables”). As accessed October 17, 2026; original programme rule. ^f1
- Detailed reports ordinarily remain private; vendors can delay or forgo public endorsement/publication (same section). Quote: "may elect to delay the publication". As accessed; original rule. ^f2
- Review Scope defines "Scope 1 Code and Architecture Assessment", trust-boundary, and glitch/side-channel levels (Scopes 1–3). As accessed; original specification. This is not a measured board-imaging programme. ^f3

## Views
- OCP advocates reusable third-party firmware reviews to reduce duplicated customer audits and improve assurance (executive summary). ^v1

## Summary
S.A.F.E. identifies device/firmware versions and scope. Empty public findings do not reveal pre-remediation totals or establish physical supply-chain integrity.

## Key numbers
- Revision 2.1, June 2026; three scope levels. Historical reviews must be interpreted under their recorded framework version.

## Methods and limits
- No published inspection recall or minimum detectable implant size. The detailed report's availability constrains independent evaluation.
- Actual outputs: [[AMI MegaRAC 2.1 SAFE - four residual issues]], [[AMI MegaRAC 3.1 SAFE - scoped empty issue list]], and MI300X short forms.
