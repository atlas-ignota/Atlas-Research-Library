---
type: source
kind: report
title: "In the Matter of Mobilewalla, Inc.: Decision and Order"
author: ["Federal Trade Commission"]
issued: 2025-01-13
publisher: "Federal Trade Commission"
link: "https://www.ftc.gov/system/files/ftc_gov/pdf/Mobilewalla-D%26O.pdf"
report-number: "Docket C-4811; FTC File 202-3196"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mobilewalla: deletion, notices and exceptions

**Provenance.** Final January 13, 2025 FTC order, read to check a May 2026 remedy report's claim about third-party confirmations. Parent checked Definition F and XII; delegated reader checked related retention, backup and monitoring provisions.

**Who is behind it.** FTC consent remedy; substantive allegations neither admitted nor denied. The order establishes required conduct, not an independent compliance result.

## Facts

- Data Product covers models, algorithms, derived data and other tools "in Respondent’s custody or control" developed using defined historic location data (Definition F, p.3). XII.B requires deletion in 120 days plus a written statement pursuant to the sworn-submission provisions. As of January 13, 2025; original scope/duty. ^f1
- XII.C requires notices within 90 days to customers who received historic location data in the preceding three years; FTC must receive "all such notices" within 10 days of sending (p.11). As of issuance; original notice-and-evidence duty. That provision does not require customers' deletion certificates. ^f2
- XII's proviso includes consent-record, deidentification/non-sensitive, narrowly bounded security/fraud and legal-preservation routes out of the wholesale deletion duties: "shall not be required to comply" under its conditions (p.11). Separately, IX/X allow inaccessible backups/archives under restrictions for individual withdrawal/deletion requests (pp.9–10). Original terms as of issuance; the backup exception is not stated as a general exception to XII. ^f3

## Views

- Library inference: the custodian limitation, exceptions and notice wording must accompany any claim of downstream algorithm destruction. A customer notice is evidence of notification, not evidence that a customer erased its copies. ^v1

## Summary

Mobilewalla's final remedy distinguishes historic source information, derived products and recipient notice. The source-data deadline is 90 days and the data-product deadline 120 days. Derived products include inferred audience segments as well as models. Their definition is expressly bounded to the respondent's custody or control.

Customers who received historic location data during a three-year lookback must be informed of the FTC requirement, subject to the stated consent qualification. The company supplies copies of its notices to the FTC under penalty of perjury. The operative provision does not require collecting customers' signed destruction confirmations. This matters because a 2026 practitioner report's footnote cites Mobilewalla for a general statement about such confirmations. The final order supports notice submission, not that stronger claimed recipient-evidence duty.

The order also illustrates why exceptions must be attached to the correct provision. The individual-consumer withdrawal and deletion sections permit inaccessible archival copies with no-use/access/disclosure restrictions and later deletion triggers. The historic wholesale destruction section has its own consent, transformation, security/fraud and legal-hold conditions. Importing one section's backup rule into another changes the remedy.

Compliance reporting, records and FTC investigatory powers provide accountability, but this source contains no actual model-copy audit or execution result. Neither a company declaration required by the text nor a later report summarizing the remedy should be counted as a completed independent deletion test.

## Key numbers

- 90 days: historic data deletion and customer notice; 120 days: Data Products; 10 days after sending: notices to FTC (XII).
- Three-year recipient lookback (XII.C), not a census of every historic recipient.

## Methods and limits

Final order checked against a secondary generalization. No actual sworn report, recipient response or independent audit obtained. Not a general-purpose-model enforcement case.
