---
type: "source"
kind: "paper"
title: "Ransomware Attack Associated With Disruptions at Adjacent Emergency Departments in the US"
author: ["Dameff, Christian","Tully, Jeffrey","Chan, Theodore C.","Castillo, Edward M.","Savage, Stefan","Maysent, Patricia","Hemmen, Thomas M.","Clay, Brian J.","Longhurst, Christopher A."]
issued: "2023-05-08"
publisher: "JAMA Network Open"
link: "http://dx.doi.org/10.1001/jamanetworkopen.2023.12270"
doi: "10.1001/jamanetworkopen.2023.12270"
accessed: "2026-10-19"
license: "CC BY"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Service restoration and backup readiness after infrastructure failures", "Critical-service continuity and downstream recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
journal: "JAMA Network Open"
volume: 6
issue: 5
pages: "e2312270"
original: "https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2804585"
reviewed-url: "https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2804585"
---

# Ransomware Attack Associated With Disruptions at Adjacent Emergency Departments in the US

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete main article read; supplements unread. San Diego observations, April 3–June 25, 2021.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2804585>), [original](<https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10167570/fullTextXML>).

## Who is behind it
UC San Diego clinicians, researchers and health-system leaders; NIH-supported lead author; no conflicts reported.

## Facts
- Two uninfected emergency departments recorded 19,857 "ED visits": 6,114 before, 7,039 during attack/recovery and 6,704 afterward. Daily means were 218.4, 251.4 and 239.4 (Results; Table 2). As of 2026-10-15 reading; original source account. ^c2i1209-03-f1
- Median "door-to-room time" rose from 21 to 31 minutes, then fell to 23 in the postattack window (Table 2; Throughput). This approximates waiting-room delay, not total stay. As of 2026-10-15 reading; original source account. ^c2i1209-03-f2

## Views
Authors urge regional cyber-disaster planning (Discussion). Observed neighboring congestion supports that concern; this single incident cannot establish how much the attack caused or whether proposed planning would prevent it. ^c2i1209-03-v1

## Methods and limits
Retrospective before/after cohort, three four-week windows; electronic records plus county diversion data. Repeat encounters counted separately; pre-triage departures excluded. No concurrent control, multiple comparisons without correction, possible seasonality/case-mix confounding. Only two neighboring departments, not all regional hospitals. Post-restoration sampling does not establish that all service metrics normalized.

## Summary

Two unaffected San Diego emergency departments experienced greater census and waiting during a neighboring health system's ransomware disruption. The article compares three four-week windows in April–June 2021; waiting-room delay rose during the attack and remained above baseline afterward. This is evidence of regional operational spillovers, with no concurrent untreated regional control. It supports regional planning but does not isolate the attack's causal contribution or establish that a particular preparedness measure works.

## Key numbers

- 19,857 visits across three four-week windows (Results).
- Daily ED census 218.4 → 251.4 → 239.4 (Table 2).
- Median door-to-room time 21 → 31 → 23 min (Table 2).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Results; Table 2 and Table 2; Throughput. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

## Full-text extraction — 2026-10-15 — codex-2 — gpt-6

Adjacent Emergency Departments 2023 - Overflow Beyond the Attacked System - Full text. Main article converted from publisher-deposited CC BY Europe PMC XML after publisher HTTP 403. Includes three structured tables and both figure captions; supplements are linked, not transcribed. Converter notes identify the electronic edition, reading limits and source-internal 102/103 stroke-activation discrepancy. ^c2ft20261015-adjacent-conversion

## 2026-10-19 — codex-1 — gpt-6

### Provenance
Read original publisher-deposited Europe PMC XML (PMC10167570): definitions, throughput, stroke results, discussion and limitations. Added clinical endpoints beyond the earlier sampled volume/wait checks; structured table rows and headers checked. Related [[Cardiac arrest outcomes at hospitals adjacent to ransomware - Pham 2024]] uses the same attack and receiving system and must not be counted as a second independent incident.

### Facts
- The authors report a "127.8% increase in visits where patients left without being seen" during the attack versus preattack four-week period (Discussion). Original 2021 data; the definition requires completed nurse triage without clinician assessment (Methods, Outcomes). This is incomplete care, not an adjudicated injury or death. ^c1harm20261019-f1
- Despite more confirmed strokes, increased alerts were "not correlated with longer times to stroke imaging" or to thrombolysis/endovascular treatment (Results, Stroke). Original 2021 process comparison; treatment groups were small and several treatment-time comparisons were not statistically tested. ^c1harm20261019-f2
- There were "no significant differences" in seven-day revisits or 30-day readmissions (Results, ED Census and Disposition). Original 2021 outcomes; no mortality outcome was measured in this paper. ^c1harm20261019-f3

### Summary and limits
The attack was associated with longer waits and more incomplete care at unaffected hospitals. Stroke imaging and treatment speed did not show the same deterioration; small treatment counts limit reassurance. This descriptive, uncontrolled three-period comparison cannot assign excess deaths or prove that diverted patients themselves had worse outcomes. Use the separate cardiac-arrest study for survival associations. Table 2 labels several rows mean (SD) even though the displayed counts and bracketed values resemble totals and percentages; this addition uses the authors' stated relative increase rather than silently relabelling those cells.
