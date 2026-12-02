---
type: source
kind: report
title: "2022 VOID Report: Get Ahead of the Incident Curve"
author: ["Nash, Courtney", "Ou, William", "Verica"]
issued: 2022
publisher: "Verica Open Incident Database"
link: "https://www.thevoid.community/report"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Cyber intrusion discovery and response-time measurements"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2022 VOID Report: Get Ahead of the Incident Curve

**Provenance.** Named report; read [37-page PDF](https://static.isthisit.nz/artifacts/blog/2022_Void_Report.pdf). Current official page links the matching Mailchimp file, which returned 403; mirror is legible and correctly titled. Page 37 names Nash as lead researcher/writer and Ou as research assistant. No public republication licence established; unavailable denotes a reuse gap.

**Who is behind it.** Chaos-engineering vendor Verica; partners include Jeli and Adaptive Capacity Labs (pp.36–37). Empirical analyses accompany advocacy for sociotechnical learning.

## Facts

- Corpus: "9,575" reports from "592" companies (p.29; graphic labels visually checked). As of 2022; original database analysis. Corpus-wide incident-year bounds are not specified. ^f1
- Simulation uses "12 different companies" and 2021 durations, initially filtered between three minutes and three days (pp.15–19). As of 2022; original replication of Davidovič's [Google/O'Reilly study](https://sre.google/resources/practices-and-processes/incident-metrics-in-sre/). ^f2
- Severity analysis uses "7,696 incidents from 10 companies" (p.25). Most windows lack correlation; significant associations are "consistently very weak" (pp.26–27). As of 2022; original Spearman analysis. ^f3

## Views

- Nash recommends replacing standalone MTTR with richer incident analysis (pp.20–22,36); recommendation exceeds what simulation alone establishes. ^v1

## Summary

Duration endpoints are negotiable. Heavy variation can hide simulated improvements. The analysis is not evidence that real corrective actions were implemented or worked.

## Key numbers

Corpus, simulation and severity populations differ; see Facts.

## Methods and limits

Public-report selection; no uniform detection/mitigation/repair clock, completion cohort or recurrence audit. Table 1 caption says hours, but methods say days; no row values used here. Statistical non-significance does not prove zero relationship.
