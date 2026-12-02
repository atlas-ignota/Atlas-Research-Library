---
type: source
kind: report
title: "2025 Lessons Learned from Commission-Led CIP Reliability Audits"
author: ["Federal Energy Regulatory Commission, Office of Electric Reliability"]
issued: 2025-10-20
publisher: "Federal Energy Regulatory Commission"
link: "https://www.ferc.gov/sites/default/files/2025-10/25._Lessons%20Learned_1014%201.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power cloud services and shared responsibility"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2025 Lessons Learned from Commission-Led CIP Reliability Audits

**Provenance.** Original FERC Office of Electric Reliability/Division of Cyber Security staff report, followed from the drafting-team white paper. Read disclaimer, methodology and third-party/cloud findings, printed pp. 9–14 (physical PDF 12–17). Full text below preserves the source's pagination.

**Who is behind it.** Federal audit staff summarizing nonpublic entity audits anonymously. The report expressly says it need not represent Commission/Commissioner views and is nonbinding. Stronger evidence of observed compliance problems than vendor claims, but not a representative failure-rate study.

## Facts

- Staff identified "two instances" of cloud EACMS/PACS use with missing agreements covering responsibilities, controls and compliance: SaaS PACS, and cloud MFA supporting EACMS/RDP access into ESP devices (printed p. 13/PDF 16). As of FY 2025; original anonymized audit findings. Both failed to demonstrate applicable CIP-004/CIP-010 compliance. ^f1
- In a separate oversight example, a vendor did not perform recurring PACS maintenance/testing within the required 24-month interval and utility oversight failed to catch it promptly (printed p. 9/PDF 12). Exact passage: "failed to conduct the testing". As of FY 2025; original audit account. It is not stated to be one of the two cases above and should not be added as a third unique cloud incident. ^f2
- Vendor claims of CIP compliance sometimes covered only the PACS access-restriction function, without demonstrating other applicable requirements (printed p. 13/PDF 16). Exact passage: "claims that their cloud services are CIP compliant". As of FY 2025; original staff finding, not proof of malicious deception. ^f3

## Views

- Staff warns providers control hosted hardware/software/data including operations, maintenance, security and physical access; under the then-enforceable suite, entities would struggle to demonstrate compliance for these functions (printed p. 14/PDF 17). ^v1
- Staff recommends oversight, documented allocation, compensating controls and impact-rating checks; high/medium entities should inspect whether cloud components undermine compliance (printed pp. 10,14/PDF 13,17). These are staff recommendations under the standards then in force, not approval of the 100-series. ^v2

## Summary

The practical problem is already observable: utilities used cloud security functions while lacking agreements or evidence sufficient to show compliance. Physical access and MFA can be security dependencies even when the cloud is not directly running the main operational EMS. The report does not show cloud-induced power loss, malicious commands, successful independent fallback or the prevalence of the problems.

## Key numbers

- Two reported cloud-role/evidence cases, with no total audited-cloud-system denominator (printed p. 13).24 months is the PACS recurring-testing rule in a distinct oversight example (printed p. 9).

## Methods and limits

Data requests, reviews, webinars/teleconferences and virtual/on-site audit work; anonymous selected entities, no disclosed population denominator. Compliance failure differs from compromised operation, and recommendations differ from binding Commission rules.
