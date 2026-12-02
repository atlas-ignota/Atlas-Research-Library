---
type: source
kind: standard
title: "FedRAMP Consolidated Rules for 2026 — Independent Verification and Validation — Rev5 Class C"
author: ["Federal Risk and Authorization Management Program"]
issued: 2026-06-24
publisher: "U.S. General Services Administration"
link: "https://www.fedramp.gov/2026/reference/rev5/c/independent-verification-and-validation/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Third-party evaluation and audit of frontier AI"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FedRAMP 2026: independent verification and validation

**Provenance.** Official consolidated-rules reference for Rev5 Class C, fetched and read at provider/assessor obligations and control cadence. Discovered by following the inventory lead. The page dates these provisions' launch June 24, 2026; this is not an assessment of earlier authorizations or proof of a given provider's transition date.

**Who is behind it.** Federal cloud assurance rules issued by GSA/FedRAMP. Normative programme requirements, with defined audiences and certification classes. The document is neither an auditor's report nor evidence that a named frontier-model host complied.

## Facts

- Assessors must verify implementation and validate effectiveness at the technical level; notes explicitly warn "don't simply review documentation or screenshots" (IVV-IAS-VIM/VEF). As of the June 2026 rules; original requirements. ^f1
- Representative sampling is allowed, but providers must "document and explain" its use (IVV-CSO-USR/DSR). As of June 2026; original requirements. ^f2
- Rev5 Class C's annual independent-assessment list includes "CM-08" system component inventory (IVV-CSF-AIA). All applicable Rev5 controls must enter independent assessments "every 3 years", and prior negative findings must recur in the next assessment (IVV-CSF-MCA/ACF). As of June 2026; original requirements. ^f3
- Assessor summaries must include process/findings per practice in the Security Decision Record and overall results, including failures/disputes, in the Certification Package Overview. FedRAMP does not require a "separate Security Assessment Plan" or Security Assessment Report for these certifications (IVV-IAS-SUM/OSA). As of June 2026; original publication/documentation rules. ^f4

## Views

- Library inference: the formal expectation is technical scrutiny, not policy review alone. The unresolved questions are the inventory's granularity/boundary, the particular controls and tests applied to weights, and what evidence outsiders can obtain. An absent publicly downloadable traditional SAR is not by itself evidence that no assessment occurred. ^v1

## Summary

The rules distinguish provider evidence of implementation and effectiveness from the independent assessor's responsibility to challenge it. They explicitly require technical examination and outcome validation, permit representative sampling with explanation, and require preserving findings in the certification package.

For the Rev5 Class C route, component inventory is among the controls assessed at least annually; every applicable control must be covered within three years, with previous negative findings revisited. These cadences should not be projected onto a different certification route or an earlier authorization without checking applicability and transition arrangements.

The publication structure also matters. FedRAMP expects findings in a Security Decision Record and package overview rather than requiring separate legacy SAP/SAR documents. A public overview can therefore be much less informative than the underlying evidence. Nothing in the portions read specifies a model-weight-copy census, independently seeded discovery challenge, backup reconstruction test or mandatory attempt to recover retired weights. These rules create a possible assurance mechanism; they do not publish its application to that endpoint.

## Key numbers

- Annual independent coverage of CM-08 for Rev5 Class C: IVV-CSF-AIA.
- Three-year maximum cycle for all applicable Rev5 controls: IVV-CSF-MCA.
- No weight-specific sample size, inventory-recall target or deletion metric specified in the read rules.

## Methods and limits

Normative programme rules, not empirical results. General independent-assessment provisions and Rev5-specific requirements are distinguished. Full transition rules, all linked definitions and the complete Rev5 control catalog were not reviewed. No claim is made that this source establishes the scope of any particular hosted model's authorization.
