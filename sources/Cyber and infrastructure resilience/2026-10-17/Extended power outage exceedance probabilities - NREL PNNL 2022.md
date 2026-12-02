---
type: "source"
kind: "report"
title: "Exceedance Probabilities and Recurrence Intervals for Extended Power Outages in the United States"
author: ["USDOE Office of Federal Energy Management Programs (FEMP)","Ericson, Sean","National Renewable Energy Laboratory (NREL), Golden, CO (United States)","Cox, Jordan","Abdelmalak, Michael","Rabinowitz, Hannah","Hotchkiss, Eliza"]
issued: "2022-10-01"
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "https://doi.org/10.2172/1894479"
doi: "10.2172/1894479"
report-number: "NREL/TP-5R00-83092; PNNL-33340"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Exceedance Probabilities and Recurrence Intervals for Extended Power Outages in the United States

**Provenance.** Read the [PNNL-hosted October 2022 report](https://www.pnnl.gov/main/publications/external/technical_reports/PNNL-33340.pdf), especially data selection, reconstruction, calibration and Tables 11–15. Table 13 row/column alignment was checked with page-specific layout-preserving extraction of physical PDF p.35, printed p.25. Found through EAGLE-I literature searches. The DOI title matches; OSTI metadata includes sponsoring/contributing organizations alongside the five named human authors. Those contributor fields are retained above.

**Who is behind it.** Sean Ericson, Jordan Cox and Eliza Hotchkiss of NREL, and Michael Abdelmalak and Hannah Rabinowitz of PNNL. DOE's Federal Energy Management Program funded this resilience-valuation study. Its intended use is planning backup and resilience investments; the authors explicitly warn that rare-event estimates have substantial uncertainty.

## Facts

- For selected major outages, the estimated contiguous-US customer-duration exceedance at one day is "35.7%" (Table 13, p.25). Original reconstruction of 2015–2021 events, not the percentage of all US customers or all outage events. ^f1
- The corresponding three-day estimate is "9.9%" (same table, contiguous-US column, three-day row). Same original reconstructed customer-outage denominator and period. ^f2
- The corresponding one-week estimate is "1.3%" (same table, one-week row). Same denominator; estimated rare customer durations, not independent observations of separate storms. ^f3
- Selection includes "620 unique major outage events" (§2.2, p.6), dated January 1, 2015–December 31, 2021, identified from OE-417 with at least 10,000 customers affected. Original linkage of event reports to county series; this is the study's selection rule, not a complete statement of OE-417 reporting thresholds. ^f4
- Reconstruction assumes stable "composition of customers" (§4, p.14) while counts decline. Original method, as of 2022. The authors explain that rolling outages or changing affected groups can overestimate individual durations; raw EAGLE-I observations do not identify these trajectories. ^f5
- The hurricane three-day entry in Table ES-2 is "33.4%" (p.vii), whereas main Table 11 gives "19.4%" at 72 hours and places 33.4% at 48 hours (p.23). Original internal inconsistency, preserved rather than resolved by assumption. ^f6

## Views

- Ericson and colleagues offer the estimates as a starting point for probabilistic resilience appraisal, with strong cautions about short observation windows, correlated customer experiences, location-specific hazards and the rarity of multiday events (§7, p.27). They recommend better access to utility histories and cause-specific analysis (§8, p.28); no precision bound or nationwide restoration guarantee is established. ^v1

## Summary

This is a particularly direct national source for the requested duration thresholds. It estimates customer interruption distributions during major incidents by connecting OE-417 event periods and states to EAGLE-I county outage counts. It also analyzes California public safety shutoffs and a selected hurricane sample. The table below records the main regional results, with the major-event denominator kept explicit.

The method replaces missing customer histories with a monotonic restoration approximation. It takes maximum county counts in four-hour intervals, marks a start when counts first exceed one-quarter of the observed peak, and an algorithmic peak when they first exceed three-quarters. It removes secondary increases, then shifts durations to account for customers losing power before the peak. The shift is three-quarters of the start-to-peak time, capped at 24 hours. It calibrates this heuristic against CPUC public-safety-shutoff circuit records. Those comparison records can themselves span first disconnection to final restoration and thus overstate individual customer durations.

The major-event distribution is useful as a reconstruction, rather than a directly measured census of customer histories. Customers can rotate during rolling outages, a county may experience sequential damage, and omitted secondary peaks can alter the tail. Many customers share a handful of storms, so the large number of affected customers does not supply equally many independent rare-event observations. Hurricane Sandy predates the sample. The study does not generally identify distribution versus transmission failure causes.

Recurrence estimates additionally combine the reconstructed distribution with EIA-861 averages, including an assumption that non-major-event interruptions are shorter than twelve hours. Those modeled per-customer recurrence estimates should be kept separate from the conditional table below. Further date and summary inconsistencies are recorded in Methods and limits.

## Key numbers

Table 13, printed p.25 / physical PDF p.35, estimated customer-duration exceedance **conditional on a selected major outage**:

| Threshold | Contiguous US | Central | Eastern | Southern | Western |
|---|---:|---:|---:|---:|---:|
| One day | 35.7% | 32.0% | 29.7% | 41.2% | 29.6% |
| Three days | 9.9% | 4.3% | 4.7% | 14.4% | 7.2% |
| One week | 1.3% | 0.7% | 0.2% | 2.2% | 0.6% |

These are customer-interruption estimates within selected events. They are neither national annual prevalence among all customers nor a distribution of whole-event recovery times. The report uses duration-exceedance language; four-hour estimation bins limit interpretation of an exact threshold boundary.

## Methods and limits

- Four-hour maxima, monotonic decline, heuristic onset/peak and a calibrated duration shift; assumptions detailed above (§4, pp.13–15).
- Main selection covers 2015–2021, but §2.1 p.4 states the EAGLE-I input ends March 2021, while Table 5 includes Hurricane Ida later in 2021. This is an unresolved edition inconsistency.
- Executive summary says six hurricanes; main Table 11 says seven. Its three-day discrepancy is in f6. Southern one-week prose on p.vii says 2.6%, while both main Table 13 and the summary table give 2.2%. Use the checked table and retain this warning.
- Earlier-report timestamp discussion refers to Eastern Standard Time; the later 2024 public-release descriptor specifies UTC. Do not transfer the older algorithm's timestamp assumptions without checking the exact input edition.
- No general causal split between distribution damage and upstream supply failures, and no confidence interval for the three national tail percentages was established in the passages read.
