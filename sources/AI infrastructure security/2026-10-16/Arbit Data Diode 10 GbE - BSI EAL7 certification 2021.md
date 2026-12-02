---
type: "source"
kind: "report"
title: "Arbit Data Diode 10 GbE: BSI-DSZ-CC-1096-2021 Certification Report"
author: ["Bundesamt für Sicherheit in der Informationstechnik"]
issued: "2021-04-07"
publisher: "BSI"
link: "https://commoncriteriaportal.org/files/epfiles/1096a_pdf.pdf"
report-number: "BSI-DSZ-CC-1096-2021"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Arbit Data Diode 10 GbE: BSI-DSZ-CC-1096-2021 Certification Report

**Provenance.** BSI's original certification record retrieved from CC Portal. Read certification, scope, test and usage sections. Product-name v1.00 is essential; this note does not establish a current 2026 renewal.

**Who is behind it.** BSI certifies TÜV Informationstechnik's evaluation; Arbit is the developer/sponsor. Public regulator/laboratory result, with detailed reports and portions of the Security Target withheld.

## Facts

- Arbit10GbE v1.00 achieved "EAL 7 augmented by ALC_FLR.1" (certificate p.3; results pp.15–16). Evaluation completed 17 March 2021, certification 7 April 2021 (p.8/certificate). Original certification,2021. ^f1
- The TOE implements a physical one-way link with "no logical behaviour" (p.11). Allowed input exits without processing; no content filtering or outbound volume cap is established. Original boundary description,2021. ^f2
- Certification assumes integrator competence, physical protection and a constrained power supply (pp.13,16); it requires protection from "unauthorized access" (p.13). Original conditions,2021. ^f3
- The report states "valid until 6 Aprilg 2026" (p.8; source typo retained). Original validity statement; renewal not checked in this session. SOGIS mutual recognition is capped at EAL4 and CCRA at EAL2 plus flaw remediation (pp.7–8), despite the domestic EAL7 result. ^f4

## Views

- TÜV/BSI concludes penetration testing confirms resistance to high attack potential in the intended environment (p.14), and recommends reassessment as attack methods evolve (p.8). Assessor conclusion, not a public exploit transcript or field-incident record. ^v1

## Summary

This report shows how a very small hardware boundary can receive a high Common Criteria assurance level. The evaluated object converts an optical input to an electrical output and prevents the reverse emission of information. It has no configurable logical interface, no error messages and no cryptographic mechanism. That narrowness is central to interpreting its formal-design and testing claims.

The assurance remains conditional on installation and environment. A competent integrator must prevent signal leakage, enforce physical access restrictions and supply the specified power. Developer and independent tests cover the relevant flow-control functions, including production sanity checks and penetration testing. The public report concludes resistance to high attack potential but does not disclose the detailed test programme or prove the security of surrounding proxy computers.

Domestic EAL7 certification and international recognition are different. The certificate gives lower recognition ceilings under CCRA and SOGIS, and a finite validity period ending in 2026 unless renewed. No renewal or complete start-to-finish evaluation interval was established here. The certificate does not establish the useful function required for an AI egress controller: an allowed flow may contain arbitrary data at any rate permitted by attached equipment.

## Key numbers

EAL7 plus ALC_FLR.1; evaluated 17 March 2021, certified 7 April 2021, original expiry 6 April 2026. Dates do not establish elapsed evaluation duration or cost.

## Methods and limits

Public report of proprietary evaluation. No universal-system security inference; validity and exact hardware version matter.
