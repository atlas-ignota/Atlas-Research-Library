---
type: "source"
kind: "report"
title: "MPC Protocol for Uniqueness Check: Security Audit Report — Worldcoin"
author: ["Hepp, Jasper","Richter, Mirco","Least Authority TFA GmbH"]
issued: "2024-04-04"
publisher: "Least Authority TFA GmbH"
link: "https://leastauthority.com/wp-content/uploads/2024/05/Least-Authority-Worldcoin-MPC-Protocol-for-Uniqueness-Check-Final-Audit-Report.pdf"
accessed: 2026-10-19
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Personhood credential transfer and Worldcoin security audits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MPC Protocol for Uniqueness Check: Security Audit Report — Worldcoin

**Provenance.** Primary audit PDF found via later SMPC audit references; overview, coverage, findings, scope and issue statuses read. First-review work, distinct from the later third-review report.

**Who is behind it.** External cryptography/security consultants; Worldcoin requested the audit. Client-defined implementation review.

## Facts
- Auditor describes a first implementation with "two independent nodes" (General Comments, PDF p. 5). As of 4 April 2024; original design review, conditional privacy assessment. ^f1
- The version lacked "encryption of the queries" containing iris-code shares (Scope, PDF p. 6). Same date; planned later-version functionality, not a reported deployed compromise. ^f2
- Auditors "did not check the correctness of the specification" (Scope, PDF p. 6). Original scope limitation, 4 April 2024. ^f3
- Issue and suggestion statuses are both "Resolved" (Specific Issues & Suggestions, PDF p. 6): dependencies and division-by-zero edge case. Original verification, not resolution of the scope exclusions. ^f4

## Views
- Least Authority recommends a follow-up implementation audit plus a specification/security-proof audit once the next version is complete (Scope). ^v1

## Summary
Least Authority examined an early implementation that divides the iris-code uniqueness comparison between two independent nodes. The stated privacy benefit assumes that nodes retain only their own shares and return the comparison result to the signup service. The report distinguishes implementation conformity with the supplied protocol from correctness of the protocol itself: the auditors assumed the design was secure and excluded the specification and its security proof from their review (General Comments, printed p. 4 / PDF p. 5).

The reviewed code was still in development and disabled in the accompanying signup repositories. Queries containing iris-code shares lacked encryption, and the design assumed semi-honest participants. These conditions limit what the report can establish about adversarial behavior or later production deployment. The auditors checked specified code revisions and integration with the signup infrastructure, including synchronization of databases, but did not assess whether test coverage was sufficient (printed pp. 4-5 / PDF pp. 5-6).

The final report marks the dependency issue and the fractional-Hamming-distance division-by-zero suggestion as resolved. Its dependency discussion nevertheless records qualifications: one vulnerable RSA dependency was considered unused in this PostgreSQL configuration, and a newly unmaintained YAML dependency was scheduled for a later upgrade (printed p. 6 / PDF p. 7). Resolution therefore refers to the auditor's scoped findings, not completion of every future enhancement. The auditors recommend a follow-up implementation audit and a separate specification audit including a security proof once the next version is ready. This is evidence about an early privacy-engineering review, with no field biometric cohort or measured false-match/false-reject results.

## Key numbers
- Two nodes in the reviewed uniqueness-check design (General Comments, printed p. 4 / PDF p. 5; original f1).
- Verification and final report: 4 April 2024 (Project Dates, printed p. 2 / PDF p. 3; original f1/f4).
- One dependency issue and one division-by-zero suggestion, each individually verified as resolved (printed pp. 5-7 / PDF pp. 6-8; original f4).

## Methods and limits
- Named repository revisions; source/dependency review. No field enrolment cohort, collusion experiment or biometric false-reject evaluation.
