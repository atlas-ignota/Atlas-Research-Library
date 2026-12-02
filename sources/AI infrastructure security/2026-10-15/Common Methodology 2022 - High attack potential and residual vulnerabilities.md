---
type: source
kind: standard
title: "Common Methodology for Information Technology Security Evaluation: Evaluation methodology, CEM:2022 Revision 1"
author: ["Common Criteria Recognition Arrangement"]
issued: 2022
publisher: "Common Criteria"
link: "https://www.commoncriteriaportal.org/files/ccfiles/CEM2022R1.pdf"
report-number: "CCMB-2022-11-006"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Common Methodology for Information Technology Security Evaluation — CEM:2022

**Provenance.** Read §17.2.5 and Annex B, particularly pp.390/392/457/462–464, following the Common Criteria lead. Cover: November 2022 Revision 1. Also checked the official current errata v1.2 (2025-10-15), especially CEM2022-R1-0109 correcting the attack-potential cross-reference to B.6: https://www.commoncriteriaportal.org/files/ccfiles/CCMB-2025-001-v1_2-Errata_Interpretation_CC_CEM_2022.pdf. No DOI shown.

**Who is behind it.** Governmental Common Criteria participants jointly responsible for the evaluation methodology. Authoritative description of evaluation work, not a claim that an evaluated device defeats every adversary.

## Facts

- AVA_VAN.5 testing need not cover attacks "beyond those which required a High attack potential" (§17.2.5.7.1, p.390). As of the read 2022 methodology; original evaluation boundary. ^f1
- An exploitable weakness beyond that level is reported "as a residual vulnerability" (same section, pp.390/392). Original provision: passing an evaluation can coexist with such a known weakness. ^f2
- The attack-potential example values are "not mathematically proven" (Annex B.6, p.457). Original caveat; not a quantified security probability. ^f3

## Views

- The methodology tells evaluators to use structured vulnerability analysis, test architecture claims and report actual penetration effort/configurations/results (§17.2.5). It permits authority-specific adjustments to the illustrative scoring (§B.6). ^v1

## Summary

High attack potential is an evaluation class, not a synonym for unlimited state resources. Its rating combines time, expertise, design knowledge, access and equipment. Operational assumptions determine whether weaknesses are exploitable in the evaluated environment.

## Key numbers

- Annex B, Tables B.2–B.3: High 20–24 points; Beyond High at least 25 (pp.462–464). These are illustrative attack ratings, not required lab months or a monetary budget.

## Methods and limits

Selected vulnerability methodology and relevant errata checked; not every assurance component, scheme-specific smartcard methodology or real certificate. The standard supplies no training-capacity benchmark.

**Library inference.** Unlimited physical access, many samples and specialist laboratories must be modeled explicitly for a hostile owner. Even AVA_VAN.5 cannot by itself certify a universal residual-training factor. A meaningful claim needs both the stated attack class and independent capacity evidence.
