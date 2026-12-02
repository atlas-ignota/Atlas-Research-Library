---
type: source
kind: paper
title: "Disaggregating power outages from disconnections: A Northern Illinois case study"
author: ["McLeod, Akua Adeneke","Nock, Destenie","Pandey, Amritanshu"]
issued: 2025-12
publisher: "iScience"
link: "http://dx.doi.org/10.1016/j.isci.2025.114134"
doi: "10.1016/j.isci.2025.114134"
license: "CC BY-NC-ND 4.0"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Disaggregating power outages from disconnections: A Northern Illinois case study

**Provenance.** Read published article through Europe PMC's full-text XML after ScienceDirect returned 403 and the US PMC helper fetched a browser challenge. DOI bib lookup verified the matching title and authors. The XML explicitly gives CC BY-NC-ND 4.0; this is used instead of bib's generic Elsevier TDM-license field. Published online November 19, 2025, in the December 2025 issue; frontmatter retains bib's issue month.

**Who is behind it.** McLeod and Nock are at Carnegie Mellon in engineering/public policy and civil/environmental engineering; Pandey is at the University of Vermont in electrical/biomedical engineering (article affiliations). Funded by the Alfred P. Sloan Foundation; authors declare no competing interests. The work seeks distributional equity insights. ComEd supplies anonymized consumption data, but the authors infer disruption type rather than receiving validated outage labels.

## Facts

- Records describe "roughly 700,000 residential customers" with energy readings in 30-minute intervals (AMI data summary). Original study of 2019 ComEd data, published 2025; these are consumption-meter observations, not county outage reconstructions. ^f1
- Account IDs are "reshuffled monthly" (AMI data summary). Original description of ComEd's anonymization, 2019 data. Consequently the same household cannot be followed by ID across month boundaries. ^f2
- The method finds "15,649,746 individual disruptions" (STAR Methods, Disruption detection & characterization). Original analysis of zero-consumption intervals lasting at least 30 minutes; this is not a validated count of physical grid outages. ^f3
- Testing produces an "F1 score of 0.96" for the outage class (STAR Methods, classification model). Original model evaluation on heuristically labeled data; correct classification is reported for 96.9% of outages and 76.0% of disconnections, not independently meter-confirmed ground truth. ^f4
- Consumption data are supplied "under a non-disclosure agreement and cannot be shared" (Data and code availability). Original access limitation, published 2025; original code is likewise not shareable. This notice concerns data/code, not the openly licensed article. ^f5

## Views

- The authors argue that meter-consumption data can help reveal localized service disparities hidden by system averages, but recommend ground-truth validation with utility outage-management records before policy benchmarking (Discussion and Limitations). Their reported classification performance is conditional on the labeling procedure; no confidence interval for 24-, 72- or 168-hour tails is supplied. ^v1

## Summary

This is a close match to the search for studies built from meter-level outage experience, with a crucial qualification: it reconstructs disruptions from electricity consumption rather than using authenticated outage/restoration events. The authors analyze anonymized ComEd half-hourly residential readings for 2019. A run of zero-consumption intervals defines a disruption, and positive consumption separates events. The working assumption is that occupied homes have a nonzero baseload.

The authors label a subset using monthly ZIP-level nonpayment-disconnection counts and county/date outage records supplied by Bluefire Studios. They then train logistic regression using temporal, weather and energy-insecurity features. Roughly 12.4 million disruptions are classified as outages and 3.3 million as disconnections (Results, Classified disruptions); these are model outputs. ZIP-level reliability summaries show spatial variation, which the authors compare with demographic indicators.

For long-duration baselines, the method has several significant limits. IDs change monthly, so an interruption crossing month end is split into separate events. Half-hourly readings miss shorter or interval-straddling disruptions and can understate measured durations by nearly an hour. A long payment disconnection falsely classified as an outage can inflate duration statistics. No direct count beyond 24, 72 or 168 hours is tabulated in the article passages read.

The article therefore demonstrates a way to study individual consumption histories while also documenting why that is not equivalent to public release of utility outage histories. Data and original code remain under NDA. The reported output is monthly ZIP/ZCTA reliability, with no clean distinction between local distribution, upstream transmission/generation failures, planned outages and major-event-day causes.

## Key numbers

- Roughly 700,000 households, 2019; 30-minute readings (AMI data summary; f1).
- 15,649,746 detected zero-consumption disruptions; approximately 12.4 million classified outages and 3.3 million classified disconnections (STAR Methods; Results).
- Outage-class test F1 0.96; 96.9% outage and 76.0% disconnection correct-classification rates (STAR Methods).

## Methods and limits

- Validation labels are inferred from aggregate auxiliary records, not verified for each meter event.
- Monthly identifier reshuffling prevents continuous annual individual histories and splits cross-month outages.
- No direct CELID24/CELID72/CELID168 publication or MED/cause-specific duration distribution established.
- Authors discuss both missed short events and inflation from falsely classified long disconnections; neither bias should be ignored.
- The prose defining SAIDI/SAIFI in the final methods subsection appears to exchange count and duration descriptions. Treat the study's labeled tables and explicit equations carefully rather than copying that prose as an index definition.
- Public article licence does not grant access to NDA-protected underlying data or code.
