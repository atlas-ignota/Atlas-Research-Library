---
type: "source"
kind: "paper"
title: "Positive-Unlabeled Learning for Agent Safety False Alarm Auditing"
author: ["Yan, Xichen","Gao, Chongyang","Chen, Kezhen","Zhang, Guangyi","Wu, Jiaqi","Wang, Lixu"]
issued: "2026-10-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.02925"
arxiv: "2610.02925"
accessed: "2026-10-16"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.02925v1"
---

# Positive-Unlabeled Learning for Agent Safety False Alarm Auditing

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2610.02925v1). Scope: Byline/license/date; §§2–4.2, ethics; Tables 1/8/11 HTML cells and associated prose. Selected external validation protocol checked.

## Who is behind it

Academic and Analogy AI authors evaluate their own method; no acknowledgments found.

## Facts

- Four settings contain "510 target alarms in total", including 239 safe alarms, with 40 safe non-alarms per setting (§4.1; Table 8). Original experiments as of 2026-10-02. ^f1
- Mean "false alarms recovered" at 5% budgets is 22.67 versus PULDA 17.00 among 27 reviews, summed over settings then averaged over three seeds (§4.2; Tables 1/11). Original experiments as of 2026-10-02; HTML columns checked. ^f2

## Views

- Yan et al. recommend keeping human review and original monitor decisions; ranking is not safety certification (Ethics Statement). ^v1

## Summary

A positive–unlabeled method ranks likely false alarms using safe non-alarms as references. Labels stay sealed while target features enter fitting. The reported yield is retrospective; live review time and harm reduction remain unmeasured.

## Key numbers

510 alarms; 27 reviews; 22.67 versus 17.00 mean recoveries (§4.2, Tables 1/11).

## Methods and limits

No artifact reproduction; setting/seed averages are not independent incident counts.
