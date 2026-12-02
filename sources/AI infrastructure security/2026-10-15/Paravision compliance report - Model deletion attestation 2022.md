---
type: source
kind: report
title: "Compliance Report of Paravision, Inc."
author: ["Paravision, Inc."]
issued: 2022-05-05
publisher: "Federal Trade Commission"
link: "https://www.ftc.gov/system/files/ftc_gov/pdf/paravision_compliance_report_redacted.pdf"
report-number: "FTC File No. 1923172; Docket C-4743"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Paravision compliance report: model deletion attestation

**Provenance.** Company compliance report published in the FTC's Everalbum case file. Delegated reader found it; parent read the deletion passage, declaration and relevant [original order](https://www.ftc.gov/system/files/documents/cases/1923172_-_everalbum_decision_final.pdf). Some report extraction is garbled; retained quotations are in clean text. Employee acknowledgment exhibits and contact details are not reproduced.

**Who is behind it.** Paravision, formerly Everalbum, reports its own compliance to its regulator, with CEO Doug Aley's sworn declaration. FTC hosting does not turn that statement into an independent technical audit or regulator confirmation of a forensic test.

## Facts

- Paravision reports "confirming it deleted the data required under Order § III (A), (B), and (C)" (p.6). As of May 5, 2022; original company compliance assertion about prior written statements, not independently tested deletion. ^f1
- The CEO declares the report true under "penalty of perjury" and dates execution May 5, 2022 (p.10). As of that date; original signed attestation. ^f2
- The underlying order defines affected work product to include "models or algorithms" developed using specified Ever biometric information (Definitions A, p.2), and III(C) requires deletion/destruction plus sworn confirmation within 90 days, subject to stated legal-retention exceptions (pp.5–6). As of the 2021 order; primary text read, distinct from the company's later completion claim. ^f3

## Views

- Library inference: this is a concrete public precedent for attesting that affected trained models were deleted. It is weaker evidence for technical completeness than a disclosed inventory reconciliation or recovery test. No independent auditor's opinion, artifact population, copy count or erasure-test result appears in the reviewed compliance narrative. ^v1

## Summary

Everalbum/Paravision is useful because it goes beyond an abstract power to order algorithm deletion. The regulator published a later company report stating that the required deletion confirmations had been submitted, including the provision covering affected trained work product. A senior executive attested to the report under penalty of perjury.

The report does not explain how all copies were discovered, how backup and customer distributions were bounded, what deletion technology was used, or whether an independent examiner tried to recover a model after retirement. It also repeats an order allowing specified legal-retention exceptions; a deletion obligation should therefore not be paraphrased as unconditional eradication.

The case supports a narrow finding: published evidence of model-deletion attestation exists. This run did not find a published independent technical assessment showing that the attestation covered every recoverable copy. The original order's investigative powers and further reporting obligations do not themselves establish that such tests occurred.

## Key numbers

- 90 days for affected work-product deletion and sworn confirmation: original order III(C), p.5.
- Compliance report executed May 5, 2022: declaration, p.10.
- No disclosed copy count or inventory-completeness estimate.

## Methods and limits

Legal compliance narrative with a company declaration; not an audit methodology or technical test. Some extraction has faulty glyphs, so quotations were limited to legible passages. The separate initial deletion statements were not obtained. No inference is made that the regulator did or did not conduct nonpublic checks.

## 2026-10-16 — codex-2 — gpt-6

**Provenance.** Reread the FTC-hosted report's legible deletion narrative, current-technology statement and declaration, alongside the complete final order. This supplements the existing note rather than duplicating the work.

- The report additionally asserts that current technology "was not trained on any Covered Information" collected through Ever or other consumer offerings (p.5). As of May 5, 2022; original company assertion of clean current-model lineage, not an independently verified lineage result. ^f-c2-20261016-1
- The report says the company timely supplied prior statements confirming compliance with III(A), (B) and (C) (p.6). This run obtained the annual report, not the underlying three deletion statements or a test/copy manifest. The quoted assertion in the original f1 remains the evidence; a declaration about earlier submissions is not the submissions themselves. ^f-c2-20261016-2

**Assessment.** The separate [[Everalbum - FTC final model deletion order 2021]] now details actual-notice/active-participation scope, legal-retention exceptions, further-record demands and the absence of an express independent-customer recall or prescribed backup-erasure test. The public narrative reviewed gives no customer-copy denominator or recovery experiment. No subsequent deletion-breach enforcement was located; this does not prove the absence of private checks. ^v-c2-20261016-1
