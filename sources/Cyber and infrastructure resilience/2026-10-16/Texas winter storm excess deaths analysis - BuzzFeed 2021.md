---
type: "source"
kind: "report"
title: "Texas winter storm excess deaths analysis"
author: ["Aldhous, Peter", "BuzzFeed News"]
issued: 2021-05-26
publisher: "BuzzFeed News"
link: "https://buzzfeednews.github.io/2021-05-tx-winter-storm-deaths/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Economic and health costs of power outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Texas winter storm excess deaths analysis

**Provenance.** Original reproducible statistical notebook accompanying BuzzFeed reporting; read methods, code and results rather than a repeated headline. Author/repository identification: https://github.com/BuzzFeedNews/2021-05-tx-winter-storm-deaths .

**Who is behind it.** Investigative data journalism, not peer-reviewed epidemiology. Public code and captured CDC data enable review; the analysis seeks deaths omitted by official disaster ascertainment.

## Facts

- The notebook estimates "702 excess deaths" in Texas in the week ending February 20, 2021, with uncertainty "426 to 978" (Excess non COVID-19 deaths section). Original model using CDC data captured May 23, 2021; not the final official storm count or an electricity-only death estimate. ^f1
- Expected weekly deaths are fit to 2015–2019 using "a smoothing spline" for seasonality and a linear component for long-term change (Calculating expected deaths). Recorded deaths with COVID-19 as underlying cause are removed from the excess calculation. Original methodology, May 2021 vintage. ^f2

## Views

- Aldhous interprets the spike as evidence the contemporaneous official tally missed substantial mortality. Comparisons with cold-affected neighboring states are suggestive; they do not isolate outage effects from cold or disrupted care. ^v1

## Summary

The notebook compares observed weekly mortality with a pre-pandemic expected-death model and reports a large non-COVID excess during Uri's peak week. It provides a publicly inspectable alternative to counting deaths explicitly certified as disaster related. Its cause-specific exploration highlights cardiovascular disease and diabetes.

The main figure is a statistical excess over a counterfactual baseline, not a list of identified victims. Its uncertainty range comes from expected-death prediction intervals. Removing recorded COVID deaths reduces one pandemic confounder but does not eliminate indirect pandemic effects, certification errors or changes in baseline mortality.

The geographic comparison cannot tell how many deaths a shorter electricity outage would have prevented. Exposure is statewide and weekly, with no person-level restoration information. Cold exposure, transport barriers and healthcare interruption co-occur. Its comparison official tally was 151 at the time; Texas's later final surveillance report counted 246, using a longer case-review period and different methodology.

## Key numbers

702 estimated excess non-COVID deaths, uncertainty 426–978, one week ending February 20, 2021; data snapshot May 23, 2021. Do not relabel this a six-month excess or final official toll.

## Methods and limits

Transparent but journalistic observational baseline modeling. Preliminary weekly data and baseline assumptions; no causal decomposition of electricity failure, cold, transport and medical disruption.
