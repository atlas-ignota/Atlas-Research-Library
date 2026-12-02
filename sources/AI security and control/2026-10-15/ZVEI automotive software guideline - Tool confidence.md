---
type: "source"
kind: "report"
title: "Best Practice Guideline — Software for Safety-Related Automotive Systems, Version 3.0"
author: ["ZVEI e. V."]
issued: "2025-01-28"
publisher: "ZVEI Electro and Digital Industry Association"
link: "https://www.zvei.org/en/press-media/publications/best-practice-guideline-software-for-safety-related-automotive-systems"
report-number: "Version 3.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Best Practice Guideline — Software for Safety-Related Automotive Systems, Version 3.0

**Provenance.** Read §§8.1–8.3, printed pp.21–23, and front/end matter in the [official PDF](https://www.zvei.org/fileadmin/user_upload/Presse_und_Medien/Publikationen/2025/Januar/Best_Practice_Guideline_Software_for_Safety-Related_Automotive_Systems/Best-Practice-Guideline-Software-for-Safety-Related-Automotive-Systems_final.pdf), downloads/fc605153d8acef6a.txt. Landing page dates publication January28,2025; PDF final page carries internal date July19,2024. Both dates are retained rather than silently reconciled.

**Who is behind it.** German electronics/digital industry association, working-group contributors including Elektrobit, Infineon and Vector. Domain practitioners interpreting ISO26262; industry interests and no regulator endorsement demonstrated. No explicit redistribution/confidentiality notice found in this edition's extract; it is retained as a focused tier2 interpretation, not a substitute for the standard.

## Facts

- ZVEI explains user accountability: "responsibility for using the tool in a suitable way remains with the user" (§8.2, p.21). As of this edition; original industry explanation of ISO26262, not a new legal requirement. ^f1
- TCL1 entails "no qualification measures" (§8.3, p.23), whereas TCL2/3 need appropriate qualification evidence. As of guide; repeated standard interpretation; [ISO26262-8 official record](https://www.iso.org/standard/68390.html) corroborates tool-confidence scope, but normative clause11 was not available. ^f2
- Table4 compares an unchecked C-code generator classified "TCL3" with fully verified output classified "TCL1" (p.22). As of guide; original illustrative classifications, not measurements or AI-specific approvals. ^f3

## Views

- ZVEI recommends evaluating actual tool functions and their workflow, then improving error prevention/detection or qualifying the tool for the target ASIL. Process changes can invalidate a previously justified TCL (§8.3). ^v1

## Summary

The tool-confidence argument combines tool impact with confidence that relevant erroneous outputs will be detected or prevented. TI1 needs an argument that malfunction cannot introduce or conceal a safety error; otherwise TI2 applies. TD1/2/3 indicate high/medium/low confidence in prevention or detection. These are assurance categories, not empirically calibrated numerical probabilities.

The guide's generator example illustrates why output assurance changes tool obligations: comprehensive tests, reviews, static analysis or a justified checker can support a lower required tool-confidence level than relying on an unchecked generator. This is relevant to AI development by inference. Its examples do not concern LLMs and cannot validate the independence or completeness of any proposed AI workflow. For TCL2/3, its menu includes use experience, structured tool development evidence, development to a safety standard and validation, selected according to TCL/ASIL.

## Key numbers

- Three TCLs; Table4 p.22 illustrates TCL3 without systematic error detection and TCL1 with sufficient output verification. These are example classifications.

## Methods and limits

Industry best-practice guide, not a certification authority or actual approval. Normative ISO26262-8 clause11 not read. A2026 draft revision of the standard is under development; no claim here that it replaced2018. This note keeps the interpretation separate from [[ISO PAS 8800 - Scope excludes AI software tools]].
