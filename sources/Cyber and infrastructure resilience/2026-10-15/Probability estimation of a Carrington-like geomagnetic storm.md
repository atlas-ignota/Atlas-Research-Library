---
type: "source"
kind: "article"
title: "Probability estimation of a Carrington-like geomagnetic storm"
author: ["Moriña, David","Serra, Isabel","Puig, Pedro","Corral, Álvaro"]
issued: "2019-02-20"
journal: "Scientific Reports"
volume: 9
article-number: 2393
publisher: "Scientific Reports"
doi: "10.1038/s41598-019-38918-8"
link: "http://dx.doi.org/10.1038/s41598-019-38918-8"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Geomagnetic storm risk and grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0"
read-edition-link: "https://www.nature.com/articles/s41598-019-38918-8"
---

# Probability estimation of a Carrington-like geomagnetic storm

## Provenance

Dot Escher draft checked against the original article delivered by Europe PMC’s full-text XML endpoint. Publisher HTML/PDF and a repository PDF were attempted; their shell routes returned challenges or 403. Main data definition and forecast passages read; supplement and code not rerun.

## Who is behind it

University mathematics researchers model storm occurrence. The source supplies statistical inference, rather than direct transformer-damage tests.

## Facts

- Dst data were "recorded hourly" during 1957–2017 (Data and Storm Definition). Original source; as of 2019-02-20. ^f1

- The study disregards waiting times “below two days”; forecast fitting uses storms under −150 nT within the sampled range extending to −400 nT (Data and Storm Definition; Figure 2). Original source; as of 2019-02-20. ^f2

## Views

- Library assessment: retain calendar dates and conditioning. Transferring this estimate to current expected grid losses requires additional evidence on exposure, protective measures and damage. ^v1

## Summary

This is a conditional waiting-time model, not a current unconditional ten-year risk estimate. The authors fit geomagnetic-storm inter-occurrence times from an hourly historical record, omit short separations, and extrapolate toward a Carrington-scale threshold. The body estimates 0.92% for 2018–2027, conditional on no comparable event since 1859, with bootstrap 95% interval 0.46%–1.87%. The abstract rounds the upper bound to 1.88%. These intervals reflect the fitted model and bootstrap procedure; they do not encompass every form of tail-model uncertainty. Nor do storm intensity probabilities directly establish damage to a particular grid. Use the specified threshold, calendar interval and conditioning when quoting the estimate.

## Key numbers

Hourly data, 1957–2017; forecast fitting uses −150 to −400 nT thresholds (Data and Storm Definition; f1–f2). Body forecast: 0.92%, bootstrap interval 0.46%–1.87% (Forecasting another Carrington event).

## Methods and limits

Historical time-series modeling; no computational replication. The forecast extrapolates threshold-dependent Weibull parameters, and its uncertainty remains conditional on those assumptions.
