---
type: "source"
kind: "report"
title: "Independent Assurance Report to Entrust Corporation: WebTrust Extended Validation SSL, 1 March 2023–29 February 2024"
author: ["Deloitte LLP"]
issued: "2024-05-21"
publisher: "Deloitte LLP / CPA Canada WebTrust"
link: "https://www.cpacanada.ca/api/getPDFWebTrust?attachmentId=6405ddb6-1916-4bd6-9d0b-f3153f79abe6"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Independent Assurance Report to Entrust Corporation: WebTrust Extended Validation SSL, 1 March 2023–29 February 2024

**Provenance.** Original signed WebTrust assurance report, linked in Entrust's audit materials; downloaded from CPA Canada's WebTrust endpoint. Read the four-page opinion and methods; attachments retained for scope reference. The descriptive title adds the engagement/period to the document's generic title.

**Who is behind it.** Deloitte reports to Entrust management under CSAE 3000 and WebTrust EV SSL v1.8, asserting professional independence. Entrust management supplies the assertion. This is a CA-commissioned reasonable-assurance engagement, with selective transaction testing; fees are not disclosed.

## Facts

- Scope covers operations in Ottawa/Toronto "throughout the period 1 March 2023 to 29 February 2024" (PDF p.1). Signed May 21, 2024 (p.4). Audit period end and opinion date are different endpoints. Original assurance report. ^f1
- Methods include "selectively testing transactions" and evaluating control operation (p.1). This is not a full-population assertion that every certificate or operational act was inspected. Original, signed 2024-05-21. ^f2
- The report contains "Basis for qualified opinion" (p.3), explicitly referencing publicly disclosed bugs 1883843, 1888714 and 1886467 for certificate defects, and 1886532/1887705 for revocation delays. It therefore incorporates public discoveries; it is not a clean opinion that ignored them. Original, signed 2024-05-21. ^f3
- Revocation finding: "As of 30 April 2024, the revocation of impacted certificates was still in progress" (p.3). This post-period observation is distinct from the February audit endpoint. Original auditor finding. ^f4
- Scope excludes evaluation of controls "at individual subscriber and relying party locations" (p.2). The WebTrust seal is symbolic and does not update the report or supply extra assurance (p.4). Original limitation, signed 2024-05-21. ^f5

- The qualification lists “26,644 EV SSL certificates” missing cPSuri, a subset of 1,969 lacking the CP OID, and 14 missing serverAuth (PDF p.3, Observation 1). Original auditor figures for the audit period; visually checked the observation column and its bullets. These differ from Mozilla's broader 26,668 snapshot and must not be pooled. ^f6

## Views

- Deloitte's opinion is favorable except for the specified qualifications (p.4); its limitations explain that human error, circumvention and later changes can undermine controls (p.2). This is bounded reasonable assurance, not an unconditional certificate-of-safety judgment. ^v1

## Summary

This original audit prevents a misleading reconstruction of the Entrust case. The May 2024 opinion was qualified. It explicitly incorporated certificate-content failures and missed revocation deadlines that had already been disclosed in public Bugzilla reports. The engagement's operational period ended before the March public discoveries, but the signed report incorporated them and described revocation still incomplete at the end of April. A study of whether earlier auditors missed the underlying problems would need older audit vintages and matched discovery records, rather than treating this report as clean.

The report also makes the assurance boundary visible. It tests selected transactions and controls against EV SSL criteria, for listed operations and CAs, while excluding subscriber/relying-party controls and future effectiveness. Its appendix enumerates scope. The qualification's counts were visually checked against the original p.3 table; they must not be merged with Mozilla's differently dated broader certificate totals.

## Key numbers

- Coverage 2023-03-01–2024-02-29; revocation status 2024-04-30; signature 2024-05-21.
- 26,644 missing-cPSuri certificates, including 1,969 missing CP OID; 14 missing serverAuth (p.3; f6).

## Methods and limits

Original assurance opinion, not an auditor-failure census. No estimate of false negatives. PDF p.3 was rendered and visually checked; no extraction-only row/column inference is used.
