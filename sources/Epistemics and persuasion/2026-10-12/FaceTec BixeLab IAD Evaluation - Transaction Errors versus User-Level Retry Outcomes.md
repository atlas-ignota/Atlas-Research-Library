---
type: source
kind: "report"
title: "Letter of Confirmation: Injection Attack Detection evaluation of FaceTec SDK Mobile v9.7.83 and Web v9.7.76"
author: ["BixeLab","Singh, Somya","Dunstone, Ted"]
issued: "2025-10-27"
publisher: "BixeLab"
link: "https://bixelab.com/wp-content/uploads/2025/11/Signed-LoC-25_BXL051-Injection.v1.0.pdf"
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
imported-from: "dot 2026-10-12/FaceTec BixeLab IAD Evaluation - Transaction Errors versus User-Level Retry Outcomes.md"
---

# Letter of Confirmation: Injection Attack Detection evaluation of FaceTec SDK Mobile v9.7.83 and Web v9.7.76

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Entire one-page confirmation letter; underlying detailed report unavailable.

**Who is behind it.** BixeLab commercial laboratory; Somya Singh and Ted Dunstone sign for the lab.

## Facts

- All 48 injection transactions resulted in rejection or retry within the controlled test. "48 IAI transactions" (p.1, Testing parameters). As of 2025-10-27. original [Source](https://bixelab.com/wp-content/uploads/2025/11/Signed-LoC-25_BXL051-Injection.v1.0.pdf). ^f1
- One of 50 legitimate presentations was misclassified, then passed within permitted retries. "1 classification error" (p.1, Testing parameters). As of 2025-10-27. original [Source](https://bixelab.com/wp-content/uploads/2025/11/Signed-LoC-25_BXL051-Injection.v1.0.pdf). ^f2

## Views

- BixeLab reports no successful exploit within the executed testing scope. Confidence/weight is limited by the reading scope above. [Source](https://bixelab.com/wp-content/uploads/2025/11/Signed-LoC-25_BXL051-Injection.v1.0.pdf). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The confirmation letter concerns named FaceTec mobile and web SDK versions, predefined devices and controlled injection routes. Its result is a scoped laboratory observation rather than a universal attack-success estimate. All tested injection transactions produced defensive outcomes, which include retry prompts. The legitimate-user result uses two denominators: one presentation-level error occurred, but the affected user subsequently passed within allowed retries. The letter also distinguishes its IAD evaluation from the laboratory's NVLAP-accredited services. A detailed report is referenced but was not read. These distinctions preserve the useful evidence of exercised protections without turning a selected test into a government certification or frictionless authentication claim.

The supplied draft additionally emphasizes that a rejection or retry is an appropriate defensive outcome without proving a frictionless legitimate-user experience. It separates the lab's accredited services from this specific IAD evaluation, which the letter says is not an NVLAP-accredited outcome. Results apply to named versions, configurations and tested attack methods; they are not evidence about all later deployments or adaptive attackers. The underlying detailed report was unavailable. The draft warns against pooling its transaction count with another laboratory's differently scoped tests. The letter permits reproduction only in full; a summary must remain recognizably a summary. These restrictions preserve the distinction between a laboratory observation, certification and broad security assurance.

## Key numbers

- 48 injection transactions; 1/50 bona-fide presentation errors.

## Methods and limits

- Controlled lab tests; version/device/attack coverage bounded.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two draft facts checked in primary text.
- Note conditional full-reproduction notice; it does not forbid reproduction in full.

Rights notice: "The letter states 'may be reproduced only in full' (p.1 note); summaries must not masquerade as reproduced letters.". 
