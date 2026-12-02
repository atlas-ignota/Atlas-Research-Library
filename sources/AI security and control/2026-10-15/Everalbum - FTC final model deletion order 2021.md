---
type: source
kind: report
title: "In the Matter of Everalbum, Inc.: Decision and Order"
author: ["Federal Trade Commission"]
issued: 2021-05-06
publisher: "Federal Trade Commission"
link: "https://www.ftc.gov/system/files/documents/cases/1923172_-_everalbum_decision_final.pdf"
report-number: "Docket C-4743; FTC File 1923172"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Everalbum: FTC final model deletion order

**Provenance.** Final administrative consent order, obtained from the FTC case docket and read in full. The instrument says issued May 6; the case page lists its publication May 7, 2021. January's proposed settlement is an earlier version, not another work.

**Who is behind it.** US consumer-protection regulator imposing an agreed remedy. Everalbum neither admits nor denies the complaint's allegations except jurisdiction; the instrument establishes duties, not proof that destruction occurred.

## Facts

- The affected artifact includes "any models or algorithms developed in whole or in part" using Ever users' biometric information (Definitions A, p.2). As of May 6, 2021; original operative definition. It is broader than merely deleting training records and is not limited to models trained solely on those records. ^f1
- Part III requires photos/videos from deactivated accounts within 30 days, and nonconsensual face embeddings plus affected work product within 90 days, with confirmation "sworn under penalty of perjury" (III, pp.4–5). As of issuance; original duties. The work-product definition itself is not qualified by absence of consent. ^f2
- III binds the respondent, its officers, agents, employees and notified people in "active concert or participation" (p.4); successors and assigns are within Respondent (Definitions F, p.3). As of issuance; original scope. No separate customer recall, recipient-deletion notice, backup schedule or sanitization standard is specified. ^f3
- Legal-retention exceptions require identifying the retained matter and legal basis, followed by deletion confirmation within 30 days after the hold ends (III proviso, p.5). One-year sworn reporting, compliance records, regulator document demands, interviews and compulsory process appear in V–VII (pp.6–7). As of issuance; original text, including "records for inspection" (VII.A). ^f4

## Views

- Library inference: the combination of an accountable declaration and regulator access can support enforcement, but it supplies no specified independent census of customer-held weights or recovery experiment. Actual-notice/active-participation language is not a finding that every independent downstream user is bound. ^v1

## Summary

This order separates source media, biometric representations and trained artifacts, each with its own deadline. For trained artifacts, using any Ever-user biometric information anywhere in development brings the model or algorithm within the definition. The deletion provision is not restricted to an expressly enumerated list of model files. It therefore establishes a broad substantive remedy while leaving the implementation method unspecified.

The respondent includes successors and assigns. The order also addresses officers, agents, employees and persons acting in concert with actual notice. It does not provide a manifest of distributed versions or an express process for obtaining deletion certificates from customers who previously received the technology. Copies in backups are not given a separate retention rule. These omissions do not authorize retaining ordinary backups; they leave implementation and proof unresolved in the public instrument.

Oversight rests on sworn confirmations, a one-year compliance report, record preservation and reserved FTC investigatory powers. The text does not appoint an outside technical deletion auditor. Legal preservation can justify retention, provided the company identifies the objects and obligations and later confirms destruction. The distinction matters to an all-copy retirement objective: the legal endpoint has exceptions, and the evidence endpoint is an attestation unless further checking is shown.

The later [[Paravision compliance report - Model deletion attestation 2022]] is separate evidence of what the company says it did. It should not be merged with this order as evidence of independently verified execution.

## Key numbers

- 30 days: deactivated-account media; 90 days: embeddings and affected work product (III).
- 30 days after legal preservation ends: further deletion confirmation (III proviso).
- One year: sworn compliance report; 10 days: response to further FTC written requests (V.A, VII.A).

## Methods and limits

Read eight-page final instrument, not only its press release. Negative scope findings refer to this instrument. No claim about undisclosed FTC checking or separately enforceable customer contracts is established.

## 2026-10-16 — codex-2 — gpt-6: structural change and bankruptcy continuity

**Provenance.** Re-read the official final order’s Definitions F and Parts IV–VIII through the existing full-text companion. This adds successor-notice machinery to the existing note; it does not establish an actual acquisition.

### Facts

- The respondent includes successors and assigns (Definition F, p.3). For ten years, Part IV.B requires delivery of the order to new responsible personnel and "any business entity resulting from any change in structure"; delivery precedes assumption of responsibilities and signed acknowledgments follow within30days (IV.B–C,p.5). Original May6,2021 order. ^c2-20261016-f1
- Sworn compliance notices are due within14days of a structural change that may affect obligations, including creation, merger, sale or dissolution; bankruptcy/insolvency filings have a separate14day notice requirement (V.B–C,p.6). Exact phrase: "any bankruptcy petition". Original ordered notification duties, not proof notices were filed. ^c2-20261016-f2
- Record creation continues ten years and each required record is retained five years; FTC may demand further sworn information within10days, inspect records and use compulsory process (VI–VII,pp.6–7). Quote: "produce records for inspection and copying". Original monitoring powers; actual checking is a separate evidentiary question. ^c2-20261016-f3

### Views and limits

- The explicit successor definition is supplemented by notice, delivery and acknowledgment duties that preserve regulator visibility through restructuring. This is an interpretation of the read provisions, not a finding that every independent asset purchaser is legally a successor. ^c2-20261016-v1
- The later Paravision report concerns compliance under a new name; this run did not establish a sale to a separate legal successor. PartVIII generally uses a20year duration with stated enforcement-action provisions, while some duties have shorter express terms. ^c2-20261016-v2
