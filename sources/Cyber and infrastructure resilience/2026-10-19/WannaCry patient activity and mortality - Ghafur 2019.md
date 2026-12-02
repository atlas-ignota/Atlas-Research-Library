---
type: "source"
kind: "paper"
title: "A retrospective impact analysis of the WannaCry cyberattack on the NHS"
author: ["Ghafur, S.","Kristensen, S.","Honeyford, K.","Martin, G.","Darzi, A.","Aylin, P."]
issued: "2019-10-02"
publisher: "npj Digital Medicine"
link: "https://doi.org/10.1038/s41746-019-0161-6"
doi: "10.1038/s41746-019-0161-6"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Patient harm and care disruption during healthcare cyberattacks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A retrospective impact analysis of the WannaCry cyberattack on the NHS

## Provenance
Original national administrative-data study, followed backward from Dameff 2023. Read main article, including Methods and mortality discussion, in [publisher-deposited XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6775064/fullTextXML); Nature's helper route returned a login/transit shell. DOI verified with bib. Full text: WannaCry patient activity and mortality - Ghafur 2019 - Full text.

## Who is behind it
Imperial College London's NIHR Patient Safety Translational Research Centre and Dr Foster Unit; patient-safety and health-services researchers. The source credits NIHR infrastructure support and states no competing interests. Observational research using NHS administrative records, rather than an official investigation of individual patients.

## Facts
- Mortality means "deaths in A&E" (Methods, Outcomes), not all inpatient deaths, 30-day mortality or delayed deaths. Data cover April 1–June 30, 2017; the attack week begins May 12. Original outcome definition. ^f1
- "There was also no significant difference in deaths in A&E between infected and non-infected trust (0 deaths (−0.1 to 0.1)" (Results, Mortality; punctuation as published). This is the estimated difference in average daily deaths per trust with its interval, not zero patient deaths or proof of zero harm. Original 2017 HES analysis. ^f2
- In infected hospitals, the authors report "a decrease of about 6% in total admissions per infected hospital per day" during the attack week, including 4% fewer emergency and 9% fewer elective admissions (Abstract). Original activity estimates; these are service-use reductions, not clinical-harm counts. ^f3

## Views
- Ghafur and colleagues warn that "mortality is a crude measure of patient harm" and that complications, morbidity and changed care processes could not be ascertained (Discussion). They also warn that disabled reporting and coding systems may conceal events. They recommend tested continuity and recovery procedures, without estimating their effectiveness. ^v1

## Summary
The study compares national hospital activity during WannaCry with surrounding weeks and compares infected with noninfected trusts. It detects reduced admissions and attendance at infected trusts without a significant increase in its measured mortality endpoint. Its value is both the observed service disruption and a carefully bounded null mortality result.

HES records were aggregated at trust-day level. The national comparison adjusts for day of week, bank holidays and trust fixed effects; the infected-trust comparison uses difference in differences. Baseline weeks are other weeks in April–June, apart from the attack and the two weeks immediately before and after. The authors find no clear national activity loss despite local decreases, consistent with redistribution and adaptation, but do not directly track every displaced patient.

The death measure is restricted to A&E. It cannot resolve later inpatient deaths, complications, delayed cancer diagnoses, primary-care effects or outcomes outside hospital. The attack's rapid containment also limits transfer to prolonged ransomware outages. A failure to detect a mortality difference should not be rephrased as a review finding that no patients were harmed.

## Key numbers
- Attack-week change at infected trusts: about −6% total admissions per trust-day, −4% emergency and −9% elective (Abstract; f3).
- Deaths in A&E: estimated infected/noninfected difference 0 per trust-day, interval −0.1 to 0.1 (Results, Mortality; f2).

## Methods and limits
The Introduction describes 34 infected and 46 affected trusts, but Methods lists 34 infected, 36 affected and 131 neither. This note does not reconcile that discrepancy or use it to infer a complete national denominator. Reporting disruption, short follow-up, coarse outcomes and potential contemporaneous changes limit causal and clinical interpretation.
