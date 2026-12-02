---
type: source
kind: paper
title: "Lagging or leading? Exploring the temporal relationship among lagging indicators in mining establishments 2006–2017"
author: ["Yorio, Patrick L.", "Haas, Emily J.", "Bell, Jennifer L.", "Moore, Susan M.", "Greenawald, Lee A."]
issued: 2020-09
publisher: "Journal of Safety Research"
link: "http://dx.doi.org/10.1016/j.jsr.2020.06.018"
doi: "10.1016/j.jsr.2020.06.018"
accessed: 2026-10-15
license: "Bib lists Elsevier TDM terms; archived version is the publicly released NIOSH author manuscript."
tier: 1
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Lagging or leading — Mining precursors and fatal events 2020

**Provenance.** Original longitudinal study, found by following empirical safety-triangle literature. Read methods, results, discussion, limitations and tables in the [NIOSH author manuscript](https://stacks.cdc.gov/view/cdc/124065/cdc_124065_DS1.pdf), available in PMC January 2023; journal edition is 2020. DOI verified. Full text: Lagging or leading - Mining precursors and fatal events 2020 - Full text.

**Who is behind it.** Authors affiliated with CDC/NIOSH laboratories for protective technology and safety research. Public occupational-safety surveillance research; relies on regulated operators' reports rather than independently observing every event.

## Facts

- Dataset contains "24,910 distinct mining establishments" in 2006–2017 (§2.2, manuscript p.6), 413 fatal-event mine-years after dichotomizing 469 fatalities, and 13,754 near misses (Table 1, p.16). As of the study period; original analysis of MSHA records. ^f1
- Near misses are serious legally reportable noninjury occurrences, including "unplanned explosions, and hoisting equipment failures" (§4.1, p.8), with roof/face falls also included. As of 2006–2017; original operationalization using MSHA reporting rules (§2.1.2), not a sample of all minor mistakes. ^f2
- For prior-year near-miss counts, Table 2 reports "Odds Ratio" 1.03, 95% CI 1.01–1.05 (Model 4, p.17), controlling logged employee hours. As of the fitted 2006–2017 sample; original. This is an odds association per additional reported event, not three percentage points of absolute fatality probability. ^f3
- A fatal-event year predicted more next-year reported near misses: "Risk Ratio" 1.67, 95% CI 1.25–2.22 (Table 3, Model 8, p.18). As of the fitted sample; original negative-binomial model result. The coefficient is for subsequent reported counts, not proof that the physical near-miss rate increased. ^f4

## Views

- Authors argue that incident metrics can have warning value, but explicitly reject an inference of "direct causation" (§5, p.11). They discuss underreporting, changing ownership/reporting norms and unmeasured mechanisms. ^v1
- Authors treat the earlier Yorio–Moore study as related evidence, with an "overlapping, but distinct" sample (§4, p.8). Injury-category results differ between periods; the studies are not independent replications (§4.2, p.9). ^v2

## Summary

This is evidence that some recorded precursors carry information about later fatalities. Mines' prior-year counts are linked to next-year outcomes using repeated-measure models, with employee hours included to address exposure. The outcome is whether any fatality occurred in a mine-year, so a multi-fatality disaster is not counted as many independent event-years.

Its near-miss category is crucial. These are not trivial slips: MSHA requires reporting serious noninjury events such as roof falls and explosions. The result therefore supports collecting hazardous events that share plausible severe-harm mechanisms, rather than a universal rule for every low-severity occurrence.

The reverse association exposes a second process. A fatality can change attention and reporting, so increased recorded near misses may reflect greater recognition, deteriorating conditions or both. The study does not separate them empirically. Its separate injury-type models also differ from the earlier study's jointly adjusted model; effect magnitudes should remain attached to the model specification.

No held-out forecasting exercise, sensitivity/specificity estimate, calibration to catastrophic events or prevention intervention is reported in the sections read. The evidence supports association with temporal ordering. It cannot establish that increasing reporting, reducing a dashboard count or using an indicator programme caused fewer fatalities.

## Key numbers

- 24,910 mines; 12 years; 469 fatalities encoded as 413 fatal-event mine-years; 13,754 near misses (§2.2, Table 1; ^f1).
- Prior-year near miss → fatal-event odds ratio 1.03 (1.01–1.05), adjusted for hours (Table 2; ^f3).
- Prior fatal-event year → subsequent near-miss count ratio 1.67 (1.25–2.22) (Table 3; ^f4).

## Methods and limits

- GEE longitudinal logistic models for fatal-event presence, and negative-binomial models for subsequent incident counts; serious MSHA-reportable event definitions.
- Operator reports, potential undercounting, limited adjustment and industry-specific mechanisms. Association need not generalize to AI or imply causality.
- The manuscript's prose sometimes describes odds ratios as probability increases. This note preserves the table's odds interpretation.
