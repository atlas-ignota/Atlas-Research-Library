---
type: "source"
kind: "report"
title: "A Study on Real-world Effectiveness of Model Year 2015–2023 Advanced Driver Assistance Systems"
author: ["Partnership for Analytics Research in Traffic Safety","MITRE Corporation"]
issued: "2025-01-06"
publisher: "MITRE"
link: "https://www.mitre.org/sites/default/files/2025-01/PR-25-0114-Study-Real-world-Effectiveness-Model-year-2015%E2%80%932023-ADAS.pdf"
report-number: "Public Release Case Number 25-0114"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Automatic emergency braking effectiveness and false activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Study on Real-world Effectiveness of Model Year 2015–2023 Advanced Driver Assistance Systems

**Provenance.** Original PARTS report, found through NHTSA/IIHS effectiveness leads and read in its actual PDF: executive summary, cohort/methods, AEB/PAEB results and limitations. No DOI identified. Full-text restriction: plain "All rights reserved" and no reuse licence; cover says "All Rights Reserved" despite public-release marking. Page 4 also contains "TLP:GREEN For Limited Release to Traffic Safety Community". No full-text copy was placed in the library.

**Who is behind it.** Government–automaker data partnership; MITRE operates as third party and conducted the work with PARTS participants. Nine OEMs contributed study data; eleven manufacturers participate in the wider partnership. Co-design and industry data enable scale but create dependence on self-reported equipment records and unavailable raw proprietary data. The government and industry participants share an interest in AEB deployment.

## Facts

- Equipment records cover approximately 98 million vehicles,168 models, MY 2015–2023; crash records span 16 states during 2016–2023 (pp. 1,3). Quote: "98 million passenger vehicles sold in the U.S." (p. 3). Linking produced 7.7 million crash-involved vehicles,2.1 million relevant to studied ADAS (p. 1). Original dataset construction, not 98 million crashes. ^f1
- AEB-equipped vehicles were estimated to "reduce front-to-rear (F-R) crashes by 49%" with 95% CI 48–50% (p. 18,4.1.1). Includes MY 2015–2023 and crashes of any reported severity. Original adjusted estimate against a rear-end-struck control crash group, not a mileage-based failure rate. ^f2
- All study AEB vehicles also had FCW: "All vehicles equipped with AEB in this study were also equipped with forward collision warning" (p. 4). Original equipment relationship; 49% does not isolate AEB from its warning component. ^f3
- PAEB was associated with "a statistically significant" 9% reduction, 95% CI 3–14%, in single-vehicle frontal injury crashes involving nonmotorists (p. 24,4.3.1). Fatal/serious/minor/possible injury classes are included; no-injury/unknown cases are excluded. The group includes nonpedestrian users and differs from IIHS's pedestrian-only endpoint. Original 2016–2023 analysis. ^f4
- The study did not capture whether systems were enabled or activated: "did not capture whether drivers had enabled or disabled ADAS features" (p. 31,5.4). Original data limitation, not an effectiveness result conditional on actual activation. ^f5

## Views

- PARTS judges results consistent with prior AEB research and calls for larger datasets, telematics and improved methods as unequipped comparison vehicles become rare (pp. 30–31). ^v1
- The report acknowledges rear-end-struck controls may be imperfect and that its 2020–2023 model-year adjustment assumes a continuation of earlier trends in log-odds space (p. 31). Those are modeling assumptions, not directly observed comparisons for every newer vehicle. ^v2

## Summary

This large government–industry analysis links manufacturer equipment data to police-reported crashes. Approximately 98 million vehicle records and 168 models are the equipment universe; the linked crash dataset contains 7.7 million involved vehicles, with 2.1 million relevant to studied ADAS. Those denominators should remain separate.

Using logistic regression and quasi-induced exposure, the report estimates a 49% reduction in front-to-rear striking crashes for AEB-equipped vehicles, with a narrow 48–50% confidence interval. All such vehicles also have FCW. The control group is rear-end-struck crashes, so the estimate is a relative crash-involvement comparison rather than an observed reduction per vehicle-mile or an intervention's demand-level reliability.

PAEB's 9% injury-crash estimate is for frontal single-vehicle crashes with nonmotorists, not only pedestrians; it therefore should not be directly contrasted with IIHS's 25–30% pedestrian estimates without accounting for different cohorts, endpoints and controls.

The authors identify unknown activation status, incompletely controlled driver behavior, underreporting and coding limitations, imperfect controls and shrinking unequipped cohorts. These are material for interpreting the precision of the reported association. The study measures avoided-crash associations and does not count false AEB stops.

## Key numbers

98 million equipment records/168 models; 16 states, 2016–2023 crashes; 7.7 million linked involved vehicles/2.1 million studied ADAS-relevant (f1). AEB 49% reduction, 95% CI 48–50%; PAEB 9%, 95% CI 3–14% with the defined injury/nonmotorist endpoint (f2,f4).

## Methods and limits

Logistic regression, equipment linkage and rear-end-struck quasi-induced controls. No system-use or mileage denominator. Cicchino 2017 reports increased rear-end-struck involvement in one FCW+AEB group, so control insensitivity deserves checking; this is a cross-source methodological caution, not an estimate that this report is biased by a particular amount.
