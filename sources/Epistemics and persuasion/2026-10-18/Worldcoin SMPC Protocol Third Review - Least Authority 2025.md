---
type: "source"
kind: "report"
title: "SMPC Protocol (Third Review): Security Audit Report — Worldcoin"
author: ["Kaplan, Anna","Least Authority TFA GmbH"]
issued: "2025-02-25"
publisher: "Least Authority TFA GmbH"
link: "https://leastauthority.com/wp-content/uploads/2025/03/Least-Authority-Worldcoin-SMPC-Protocol-3rd-Review-Updated-Final-Audit-Report.pdf"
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

# SMPC Protocol (Third Review): Security Audit Report — Worldcoin

**Provenance.** Primary updated final report read completely, reached via the auditor's World archive and February 2025 announcement: https://leastauthority.com/blog/audit-of-world-smpc-protocol-3rd-review/.

**Who is behind it.** Anna Kaplan, cryptography researcher/engineer at external auditor Least Authority; commissioned by Tools for Humanity. Narrow version-delta review.

## Facts
- Coverage is "Limited to the V2 delta"; CPU and V3 crates excluded (Coverage, PDF p. 3). Initial work 16–31 October 2024; verification 24 February 2025; updated report 25 February. Original audit metadata. ^f1
- Reviewed changes protect iris masks using Shamir shares, add two-eye/deletion support and encrypted-share handling (General Comments, PDF pp. 4–5); auditors "did not identify any issues" in those reviewed areas. Original scoped finding, as of 25 February 2025. ^f2
- Protocol-specification suggestion is "Resolved"; distance-representation efficiency suggestion is "Planned" (Specific Issues/Suggestions, PDF pp. 5–7). Original auditor verification; not a biometric accuracy rating. ^f3

## Views
- Least Authority assesses scoped code/test coverage favorably and encourages the removal of client-seeded randomness (PDF p. 5). ^v1

## Summary
Least Authority reviewed changes to Worldcoin's second-version SMPC implementation following its previous review. The report identifies a bounded change set, including 297 merge commits, rather than an assessment of every version or the entire Worldcoin system (General Comments, printed p. 3 / PDF p. 4). The target revision and excluded CPU and V3 crates are specified in Coverage. Tools for Humanity commissioned the review, and the auditor performed manual code review followed by a client-response and verification process.

The main privacy change extends Shamir sharing to iris masks as well as iris codes during HNSW search. Other reviewed changes support both eyes, deletion, encrypted-share handling, batching, removal of client-seeded randomness, and improved key handling (printed pp. 3-4 / PDF pp. 4-5). The auditor reports no identified issues in the discussed changes and describes the code and updated tests favorably. These are scoped review findings, rather than measured privacy or biometric error rates in a deployed population.

The report tracks two suggestions individually. Documentation of the protocol specification was resolved after the team supplied an HNSW specification. Representing distances as Shamir shares was still planned, with computational tradeoffs discussed (printed pp. 5-6 / PDF pp. 6-7). The updated final report is dated 25 February 2025. It is useful evidence about this implementation delta and remediation status; it does not independently establish production configuration, node independence, biometric uniqueness accuracy, or deployment-wide unlinkability.

## Key numbers
- 297 merge commits in the reviewed delta (General Comments, printed p. 3 / PDF p. 4; conversion fact below).
- Initial code review: 16-31 October 2024; verification: 24 February 2025; updated final report: 25 February 2025 (Project Dates, printed p. 2 / PDF p. 3; original f1).
- Two suggestions: specification documentation resolved; distance representation planned (individual Verification sections, printed pp. 5-6 / PDF pp. 6-7; original f3).

## Methods and limits
- Manual source review of specified changes, with client remediation. No independent duplicate/false-reject cohort or production-device attestation.
