---
type: source
kind: "report"
title: "Letter of Confirmation: Injection Attack Detection evaluation of Aware FaceLiveness v4.22"
author: ["BixeLab","Singh, Somya","Dunstone, Ted"]
issued: "2026-04-30"
publisher: "BixeLab"
link: "https://bixelab.com/wp-content/uploads/2026/05/LoC_26_BXL053_Injectionv10.pdf"
accessed: "2026-10-12"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: unknown
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Aware FaceLiveness IAD Evaluation - Six Hundred Attempts and Explicit Scope Limits.md"
---

# Letter of Confirmation: Injection Attack Detection evaluation of Aware FaceLiveness v4.22

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Entire one-page laboratory letter.

**Who is behind it.** Independent biometric laboratory letter signed by its operations manager and senior responsible officer; evaluates commercial Aware product.

## Facts

- All 600hooked-capture injection transactions were classified SPOOF. "600 IAI transactions" (Testing parameters,p.1). As of 2026-04-30. This source is original for its reported study, framework, test, or program description. [Source](https://bixelab.com/wp-content/uploads/2026/05/LoC_26_BXL053_Injectionv10.pdf). ^f1
- There were300bona-fide runs with no observed errors. "300 total, BPCER of 0%" (Testing parameters,p.1). As of 2026-04-30. This source is original for its reported study, framework, test, or program description. [Source](https://bixelab.com/wp-content/uploads/2026/05/LoC_26_BXL053_Injectionv10.pdf). ^f2

## Views

- BixeLab reports no successful sensor-level bypass within executed testing. Confidence/weight is limited by the reading scope above. [Source](https://bixelab.com/wp-content/uploads/2026/05/LoC_26_BXL053_Injectionv10.pdf). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This one-page laboratory confirmation letter reports a bounded injection-attack evaluation of Aware FaceLiveness version 4.22. The checked letter distinguishes formal sensor-level injection attempts from bona-fide transactions and from exploratory API-layer interception. Android and iOS capture paths were tested with specified attack instruments. All formal injection attempts returned spoof classifications, while the bona-fide runs produced no observed classification errors. These are separate denominators, rather than a single count of attacks.

The supplied draft additionally specifies build and operating-system versions, 600 injection attempts, 300 bona-fide transactions and ten instrument species. Those details identify what the conclusion covers. They do not establish robustness against every device, capture path, attack adaptation or later software version. The underlying detailed test report was unavailable to the importer.

The letter explicitly says the evaluation does not yield an NVLAP-accredited outcome. Laboratory accreditation should therefore not be used to imply accreditation of this particular result. It also recommends clearer logging that separates injection detection from presentation-attack signals. The source provides more direct, version-specific assurance than a supplier announcement, but remains a short summary of executed conditions. Zero observed failures is not a universal reliability guarantee or an estimated real-world fraud rate. The useful lesson is to retain the test boundary, attack denominator and accreditation scope whenever quoting biometric assurance claims.

## Key numbers

- 600 attacks and 300bona-fide runs (p.1).

## Methods and limits

- Bounded laboratory confirmation; underlying test report not read.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.
