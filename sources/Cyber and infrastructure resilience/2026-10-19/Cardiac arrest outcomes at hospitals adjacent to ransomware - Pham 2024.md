---
type: "source"
kind: "paper"
title: "Ransomware Cyberattack Associated With Cardiac Arrest Incidence and Outcomes at Untargeted, Adjacent Hospitals"
author: ["Pham, Thaidan T.","Loo, Theoren M.","Malhotra, Atul","Longhurst, Christopher A.","Hylton, Diana","Dameff, Christian","Tully, Jeffrey","Wardi, Gabriel","Sell, Rebecca E.","Pearce, Alex K."]
issued: "2024-04"
publisher: "Critical Care Explorations"
link: "https://doi.org/10.1097/CCE.0000000000001079"
doi: "10.1097/cce.0000000000001079"
license: "CC BY-NC-ND 4.0"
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

# Ransomware Cyberattack Associated With Cardiac Arrest Incidence and Outcomes at Untargeted, Adjacent Hospitals

## Provenance
Original clinical cohort, found by following the neighbouring-ED literature. Read the main article, methods, Table 1 and discussion in publisher-deposited [Europe PMC XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11008621/fullTextXML). Checked table cells against their structured rows and phase headers, rather than flattened PDF text. DOI metadata verified with bib. Same May 2021 San Diego incident and receiving system as [[Adjacent Emergency Departments 2023 - Overflow Beyond the Attacked System]]; these are related analyses, not independent attacks. Full text: Cardiac arrest outcomes at hospitals adjacent to ransomware - Pham 2024 - Full text.

## Who is behind it
UC San Diego and University of Washington clinical researchers, including leadership of the receiving health system. NIH research support disclosed; several authors disclose medical-industry funding, including Zoll. This is a study of their own system's experience, not independent adjudication of attack-caused deaths.

## Facts
- The cohort comprises "78 total CAs: 44 out-of-hospital CAs (OHCAs) and 34 in-hospital CAs" (Abstract, Measurements and Main Results). Two untargeted hospitals; three 28-day periods: April 3–30, May 1–28 and May 29–June 25, 2021. Original encounter data. ^f1
- Total arrests increased "21 vs. 38" from before to during the attack, then fell to 19 (Results; Table 1). However, the denominator-adjusted daily incidence per 1,000 admissions did not differ significantly: "0.9 [0.8] vs. attack 1.6 [1.6] vs. post-attack 0.8 [0.8]; p = 0.20" (Results). Original 2021 data; arrest counts do not establish increased risk per admitted patient. ^f2
- Overall survival to discharge fell from 9/21 (42.9%) to 7/38 (18.4%), then was 9/19 (47.4%): the authors report "18.4% vs. 42.9%; p = 0.04" for attack versus before (Results; Table 1, Survival to discharge). Original 2021 outcomes among arrest cases, not all hospital patients. ^f3
- For OHCA, survival with favourable neurological outcome fell "40.0% vs. 4.5%; p = 0.02" (Results), corresponding to 4/10 versus 1/22 arrests (Table 1). This combines survival and neurological function; OHCA survival to discharge alone was 4/10 versus 4/22 and its three-phase test was not significant (p=0.24). Original 2021 data. ^f4

## Views
- Pham and colleagues propose that EMS diversion and crowding could explain worse outcomes, but call the diversion mechanism "speculative" and lack case-specific transport/resuscitation data (Discussion and Conclusions). They recommend regional cyber-disaster planning; no intervention effect is estimated. ^v1

## Summary
This retrospective cohort examines a serious endpoint at hospitals that were not infected. More cardiac-arrest patients arrived during the adjacent health system's ransomware interruption, and a smaller fraction survived to discharge. The adverse neurological-survival association is especially marked among out-of-hospital arrests. The study therefore goes beyond the earlier analysis of waiting and stroke-process measures at the same receiving system.

Its strongest limits concern attribution and denominators. Higher counts coincided with higher hospital census, and arrest incidence per 1,000 admissions did not significantly increase. Cases were few, there was no concurrent untreated control system, and important predictors such as arrest downtime, witness status, bystander CPR and EMS treatment were unavailable. ARIMA forecasting adds a historical comparator for monthly counts, not an adjusted causal estimate of individual mortality. No individual death was officially attributed to ransomware by this study.

## Key numbers
- 78 arrests across three 28-day phases; 21/38/19 by phase (f1–f2).
- Survival to discharge, all arrests: 42.9%/18.4%/47.4% (f3).
- OHCA favourable neurological survival: 4/10 before and 1/22 during (f4).

## Methods and limits
Figure 1 caption calls January 2016–April 2021 a four-year period, while Methods starts January 2017. The four-week phase total is 38 arrests; the May calendar-month forecast comparison is 41 observed versus 27 forecast, a different window. Do not interchange those values or silently repair the article.
