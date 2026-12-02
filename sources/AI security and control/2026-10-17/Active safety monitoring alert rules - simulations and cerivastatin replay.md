---
type: "source"
kind: "paper"
title: "Active Safety Monitoring of New Medical Products Using Electronic Healthcare Data"
author: ["Gagne, Joshua J.","Rassen, Jeremy A.","Walker, Alexander M.","Glynn, Robert J.","Schneeweiss, Sebastian"]
issued: "2012-03"
publisher: "Epidemiology"
link: "https://doi.org/10.1097/EDE.0b013e3182459d7d"
doi: "10.1097/ede.0b013e3182459d7d"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Medical safety signals and intervention clocks"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Active Safety Monitoring of New Medical Products Using Electronic Healthcare Data

**Provenance.** Primary manuscript read by delegated reader via [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3285473/); source subtitle is “Selecting alerting rules,” omitted by DOI helper. XML helper route failed; no full text made.

**Who is behind it.** Harvard/Brigham pharmacoepidemiologists; NIH and BWH–HealthCore funding. Authors participated in Mini-Sentinel, but FDA did not fund this study.

## Facts

- **Simulation:** 93 configurations across five algorithm classes, 60 parameter combinations and 10,000 replications each: "for a total of 600,000 simulations" (Methods, Simulation study). Original methods experiment, published 2012. ^f1
- **Separate historical replay:** 3,530 matched cerivastatin/atorvastatin pairs and six exposed events; seven selected algorithms alerted by June 2001, "two months before cerivastatin was withdrawn from the market" (Results, Application to cerivastatin and rhabdomyolysis). Earliest reconstructed alert: September 2000. **No deployed Sentinel detection or regulator response delay is observed.** ^f2

## Views

- Authors find no universally best algorithm: performance depends on event frequency and the relative cost of missed and false alerts (Discussion). ^v1

## Summary

Simulation evaluates alerting tradeoffs; the empirical example replays a known drug-outcome problem. Pre-withdrawal alert dates illustrate potential warning opportunity.

## Key numbers

- Simulations: f1; retrospective replay: f2.

## Methods and limits

Prespecified outcome, retrospective replay, and constructed simulation assumptions restrict prospective inference. Event-based metrics account for events before/after alerting rather than just binary classification.
