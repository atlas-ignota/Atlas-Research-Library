---
type: "source"
kind: "report"
title: "HyperLink AWS Nitro TEE Rapid Review: Security Assessment"
author: ["Bottinelli, Paul","Trail of Bits"]
issued: "2026-03-04"
publisher: "Trail of Bits"
link: "https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-03-hyperlink-awsnitrotee-securityreview.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# HyperLink AWS Nitro TEE Rapid Review: Security Assessment

**Provenance.** Imported from dot escher's HyperLink AWS Nitro TEE - Assessor Summary and Trust Boundaries.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** External security specialists reporting an assessment or vulnerability investigation; commercial client work and services can shape the selection and framing.

## Facts

- The assessor reports a 2.2-week review and 24 findings. Exact excerpt: "24 issues: 3 high, 7 medium, 9 low, and 5 informational" (Assessor summary opening paragraph). As reported in the edition dated 2026-03-04; Assessor's own commissioned review [Assessor summary](https://trailofbits.com/library/hyperlink-aws-nitro-tee/). ^f1
- Fix review Jan 29–30, 2026; covers specific findings and source/configuration areas, not comprehensive system analysis. Exact excerpt: "HyperLink has resolved 22 issues and has partially resolved two issues" (printed p.76, Appendix D Fix Review Results). As reported in the edition dated 2026-03-04; Original assessor fix review ^f2
- Finding 2 original substitution attack addressed but review describes architectural/mutual-authentication/channel-binding limitations. Finding 4 partial in PR 618 because on-chain attestation, binary transparency and public verification APIs still missing. Exact excerpt: "Partially resolved in PR #614." (printed p.79, TOB-HLTEE-2 Detailed Fix Review Results). As reported in the edition dated 2026-03-04; Original assessor fix review ^f3

## Views

- Trail of Bits, a client-commissioned external assessor, says its fix review addressed the listed findings. Substantial ancillary changes were outside a comprehensive review and could introduce new vulnerabilities. This is bounded independent retesting, with two findings still partly resolved. Source authors/organization: Bottinelli, Paul; Trail of Bits. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

The March 4 final security assessment details 24 findings in HyperLink's Nitro application, spanning key binding, attestation workflows, snapshot rollback, timestamp/version checks and CI access to KMS policies. A January 29–30 fix review found 22 resolved and 2 partly resolved. The remaining partial findings concern protocol/registration architecture; substantial ancillary code changes exceeded fix-review scope. This is specific source/configuration assurance, not an independent deployed-fleet or AI-weight-custody measurement.

The assessor reports a 2.2-week review and 24 findings. Fix review Jan 29–30, 2026; covers specific findings and source/configuration areas, not comprehensive system analysis.

## Methods and limits

Full assessor summary, PDF cover/summary and AppendixD including detailed partial fixes; other detailed findings sampled Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-03-hyperlink-awsnitrotee-securityreview.pdf)

## Reproduction

PUBLIC on report cover/footer; no restrictive notice or All rights reserved found in report text
