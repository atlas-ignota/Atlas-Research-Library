---
type: source
kind: report
title: "United States v. Kurbo Inc. and WW International Inc.: Stipulated Order for Permanent Injunction, Civil Penalty Judgment, and Other Relief"
author: ["United States District Court, Northern District of California"]
issued: 2022-03-03
publisher: "United States District Court, Northern District of California / Federal Trade Commission"
link: "https://www.ftc.gov/system/files/ftc_gov/pdf/wwkurbostipulatedorder.pdf"
report-number: "3:22-cv-00946-TSH; Document 15; FTC File 1923228"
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

# Kurbo and WW: model deletion order

**Provenance.** Court order in the FTC/DOJ COPPA case, read from the FTC-hosted PDF. Although its running footer still says proposed, Document 15 is filed March 3, 2022 and the judge's signed entry on p.14 dates it March 3. The FTC docket posted it March 4. Appendix A reproduces the then-applicable COPPA Rule.

**Who is behind it.** Federal court entering a settlement sought by DOJ for the FTC. Defendants neither admit nor deny substantive allegations; the $1.5 million judgment is the initial COPPA settlement, not a later penalty for failing to delete.

## Facts

- Affected work product means "any models or algorithms developed in whole or in part" using personal information collected from children through Kurbo (Definition A, p.2). As of March 3, 2022; original legal definition. Unlike source-data destruction, the model clause is not conditional on obtaining renewed parental consent. ^f1
- II.B gives 30 days to destroy personal information from accounts lacking direct notice and verifiable parental consent; II.C requires a sworn 90-day account-outcome report, and II.D requires deleting affected work product within 90 days, with confirmation "sworn under penalty of perjury" (pp.7–8). As of entry; original obligations. ^f2
- II covers defendants, officers, agents, employees, attorneys and notified persons in "active concert or participation" (p.7); successors and assigns are included (Definition D). The Operator definition includes collection/maintenance by an agent or service provider (p.3). As of entry; original text. No express independent-customer recall or backup-erasure protocol appears. ^f3
- II.E permits specified legal retention with detailed reporting and a further sworn deletion statement within 30 days after the obligation ends. V–VII require one-year sworn compliance reporting and records; FTC/DOJ can demand information and depositions within 14 days (pp.8,10–13), including "documents for inspection" (VII.A). As of entry; original duties and powers. ^f4

## Views

- Library inference: this order improves the measurable source-account denominator by requiring counts of consent, rejection, nonresponse and deletion requests. It does not supply an analogous population of model copies, downstream deployments or recoverable backups. ^v1

## Summary

The order reaches both unlawfully retained children's information and trained artifacts. Accounts can retain source information after direct notice and verifiable parental consent, but the affected-work-product definition encompasses models developed using children's Kurbo information without an equivalent consent exemption. This is why the actual definition matters more than a headline describing only illegally obtained data.

The compliance design specifies account-level reporting: numbers notified, consenting, refusing, not responding, requesting deletion and asking questions. Model deletion receives a sworn confirmation requirement rather than a required artifact inventory or reproducible erasure test. The text specifies no particular machine-unlearning method and does not say that front-end filtering would satisfy destruction.

The defendants' agents, service providers and successors appear through definitions and addressee language, but an unrelated recipient is not automatically proved bound merely by having a copy. No dedicated recipient-notification or recipient-certification provision comparable to later data-broker orders appears. Backup copies are not separately named. Legal preservation exceptions remain, with later confirmation required.

FTC/DOJ retain strong discovery and monitoring tools, and the court retains enforcement jurisdiction. Those are available powers, not published evidence of their exercise. The FTC case page inspected on October 15, 2026 lists the order, complaint and entry motion but no company deletion statement or independent deletion assessment. Searches for Kurbo compliance reports found commentary repeating the duty, not a report establishing execution. The record inspected therefore supports an issued order, with actual model destruction unverified publicly in this run.

## Key numbers

- 30 days: source-account data destruction; 90 days: account report and work-product destruction/confirmation (II.B–D).
- One year after last food/weight/activity tracking: maximum specified retention period under the required future schedule (II.F).
- $1.5 million: initial civil penalty (III), not deletion-noncompliance enforcement.

## Methods and limits

Read definitions and operative pp.6–14; retained the full official PDF text including COPPA appendix. Public docket/search absence does not show reports were never submitted or that nonpublic checks did not occur.
