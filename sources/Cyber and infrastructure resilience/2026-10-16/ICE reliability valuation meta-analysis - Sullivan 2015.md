---
type: "source"
kind: "report"
title: "Updated Value of Service Reliability Estimates for Electric Utility Customers in the United States"
author: ["Sullivan, Michael J.", "Schellenberg, Josh", "Blundell, Marshall"]
issued: 2015-01-01
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1172643"
doi: "10.2172/1172643"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Economic and health costs of power outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "LBNL-6941E"
---

# Updated Value of Service Reliability Estimates for Electric Utility Customers in the United States

**Provenance.** Original DOE-funded Nexant/LBNL report, downloaded from OSTI; read its executive summary, model overview and limitations. DOI bibliography verified. The DOI record mixes institutional contributors with people; author names here follow the document's Principal Authors byline.

**Who is behind it.** Nexant interruption-cost specialists working for Berkeley Lab/DOE. The underlying surveys were sponsored independently by utilities, with geography and timing reflecting those utilities' planning concerns.

## Facts

- The meta-dataset contains "34 different datasets" from ten utilities' 1989–2012 surveys (Abstract, p.iv). As of January 2015; original pooled statistical analysis of earlier survey data, not a new real-outage loss measurement. ^f1
- The final reported functions "truncate the estimates at 16 hours" because observations beyond 12 hours were sparse (p.48). Such observations account for about 2–3% of each customer class (p.49). Original methodological limitation. ^f2

## Views

- Sullivan, Schellenberg and Blundell say their estimates are "not appropriate for resiliency planning" (pp.xiv,48): costs change for interruptions of 24 hours or more and indirect economic effects are excluded. No quantified confidence attached to this boundary. ^v1

## Summary

The report updates the statistical basis of the original ICE calculator. It combines utility surveys that used sufficiently similar direct-cost or willingness-to-pay methods and fits two-part customer damage functions for residential, small commercial/industrial, and medium/large commercial/industrial customers. Predictors include interruption duration, timing, customer characteristics and geography; model selection seeks a smaller set of inputs without sacrificing predictive performance.

Its chief relevance to long outages is a warning about extrapolation. Although the updated tool could go beyond the original eight-hour limit, very few observations covered longer than 12 hours. The final tables therefore stop at 16 hours. Region, survey year and scenario design were correlated, preventing a clean separation of their effects. Northeastern/mid-Atlantic customers were absent and Great Lakes coverage was limited; much of the database was already old. None of these survey estimates captures supply-chain spillovers or the changing mechanisms of a weeks-long disruption.

## Key numbers

- 34 datasets; ten utilities; survey years 1989–2012 (Abstract).
- Approximately 2–3% of observations exceed 12 hours; reported functions stop at 16 hours (pp.48–49).

## Methods and limits

Pooled stated-preference/customer-cost regressions with cross-validation. This is a reliability valuation baseline, not an empirical test of a days-to-weeks damage curve. The 2013 Downtown San Francisco long-duration study cited in footnote 12 was not obtained.
