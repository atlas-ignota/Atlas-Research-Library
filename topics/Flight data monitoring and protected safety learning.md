---
type: topic
title: "Flight data monitoring and protected safety learning"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Flight data monitoring and protected safety learning

**Scope.** Flight Operational Quality Assurance (FOQA) and flight data monitoring (FDM): routine-operation baselines, participation, valid-data capture, identity access, enforcement/publication protections and corrective feedback. Neighbours are [[Incident-reporting completeness and surveillance denominators]], [[Protected incident reporting and verified corrective action]] and [[Incident report fields and coding reliability]].

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. Programme enrollment, monitored aircraft, observed flights and accident outcomes are different denominators. Historic and prospective provisions retain their edition and applicability dates.

## Overview

- **US FOQA remains voluntary, with conditional protection and aggregate reporting.** FAA guidance distinguishes programme adoption from approval; the regulation conditions protection on an approved plan and corrective action [FAA AC 120-82 f1/f8](../sources/AI%20security%20and%20control/2026-10-19/Flight%20Operational%20Quality%20Assurance%20-%20FAA%20AC%20120-82.md) [14 CFR 13.401 f2–f6](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20enforcement%20protections%20-%2014%20CFR%2013.401.md).
- **Mandatory monitoring does not establish complete capture.** EASA reports unknown capture rates and unmonitored phases; prospective 2028 AMC introduces explicit collection and processing objectives [EASA examples f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Enhanced%20implementation%20of%20FDM%20programmes%20-%20EASA%20NPA%202024-02.md) [ORO.AOC.130 f6–f7](../sources/AI%20security%20and%20control/2026-10-19/Flight%20data%20monitoring%20-%20EASA%20ORO.AOC.130%20and%20AMC%20GM.md).
- **Feedback has limited programme-specific outcome evidence.** A single-fleet time series reports persistent reductions in two selected exceedances, while descriptive C-FOQA trends lack a causal comparison [Lowe et al. f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Perceptions%20and%20Efficacy%20of%20FOQA%20Programs%20Among%20Small-Scale%20Operators%20-%20FAA%202012.md) [C-FOQA f1–f3](../sources/AI%20security%20and%20control/2026-10-19/2009%20Annual%20C-FOQA%20Statistical%20Summary%20Report.md).

## Facts

### Participation and observed-flight denominators

- GAO's 1997 account identifies about 33 foreign and four US programmes. It distinguishes quantitative routine-flight data from crew explanations and warns that claimed accident savings used an unverified hypothetical 1% reduction [GAO 1997 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Efforts%20to%20Implement%20Flight%20Operational%20Quality%20Assurance%20Programs%20-%20GAO%201997.md).
- The FAA's February 2021 roster contains 57 operator rows, counted by the source-note reader; it spans several operating types and supplies no fleet or flight-share denominator [FAA roster f1–f2](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20Participants%20-%20FAA%20February%202021.md).
- FAA's 2026 collection notices estimate 69 air-carrier respondents comprising 57 existing and 12 new programmes. Repeated notices are one estimate, not two independent adoption measurements [FAA notices f1–f3](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20information%20collection%20renewal%20-%20FAA%202026.md).
- The 2009 C-FOQA sample contains 27 aircraft. Reported unstable approaches fell from 12.8% in 2006 to 4.5% in 2009, expressed as percentages of the eligible flight set; no fixed-cohort or untreated comparison is supplied [C-FOQA f1–f3](../sources/AI%20security%20and%20control/2026-10-19/2009%20Annual%20C-FOQA%20Statistical%20Summary%20Report.md).

### Requirements, capture and processing

- ICAO's inspected 2018 Annex 6 requires an FDAP above 27,000 kg and transfers source protection to Annex 19 from November 7, 2019. Its neighbouring 20,000 kg language is a historical recommendation [Annex 6 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Flight%20data%20analysis%20requirements%20-%20ICAO%20Annex%206%20Part%20I%202018.md).
- EU ORO.AOC.130 requires nonpunitive FDM above 27,000 kg. From January 1, 2028, replacement AMC sets valid-data objectives of 60% for operators with fewer than 20 covered aircraft and 80% for larger operators, excluding aircraft below 50 flights; separate processing and event-validation targets use different denominators [ORO.AOC.130 f1–f7](../sources/AI%20security%20and%20control/2026-10-19/Flight%20data%20monitoring%20-%20EASA%20ORO.AOC.130%20and%20AMC%20GM.md).
- EASA's anonymized inspection examples include an operator unable to state capture rate, unmonitored phases and poorly chosen thresholds. The examples supply neither a sample size nor a prevalence estimate [EASA f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Enhanced%20implementation%20of%20FDM%20programmes%20-%20EASA%20NPA%202024-02.md).
- Transport Canada's September 2026 circular describes Canadian international-scheduled-operation scope separately from ICAO thresholds. It says inspectors shall not collect FDM data during programme surveillance and separates safety analysis from enforcement [Transport Canada f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Flight%20Data%20Monitoring%20Program%20-%20Transport%20Canada%20AC%20700-068.md).

### Protection, custody and corrective action

- FAA guidance describes routine operational measurements, identity access through a gatekeeper and follow-up of corrective actions. Its example's seven-day de-identification period is illustrative and inconsistently uses business/calendar days [FAA AC 120-82 f2–f8](../sources/AI%20security%20and%20control/2026-10-19/Flight%20Operational%20Quality%20Assurance%20-%20FAA%20AC%20120-82.md).
- Section 13.401 requires aggregate provision and a maintained plan; the enforcement restriction excludes criminal or deliberate acts and approval can be withdrawn for failed correction. It does not create universal employer-discipline immunity [14 CFR 13.401 f1–f6](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20enforcement%20protections%20-%2014%20CFR%2013.401.md).
- FAA Order 8000.81 protects designated identifiable submissions and derivatives, permits de-identified public learning and requires written undertakings for transfer to another agency. Raw flight-data handover is not an approval condition [FAA designation f1–f5](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20public%20disclosure%20designation%20-%20FAA%20Order%208000.81.md).
- ICAO Annex 19 provides conditional safety-data protection, specified competent-authority exceptions and safeguards. Annex 13 investigation records follow their separate protection regime [Annex 19 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Safety%20data%20protections%20-%20ICAO%20Annex%2019%20Appendix%203.md).

### Outcome evidence

- Lowe and colleagues analyze 53 monthly observations covering 5,194 flights, July 2006–November 2010. Interrupted time-series models find significant persistent reductions after event-specific feedback in two selected exceedances; confidential monthly data prevent public reconstruction and no accident reduction is estimated [Lowe et al. f1–f6](../sources/AI%20security%20and%20control/2026-10-19/Perceptions%20and%20Efficacy%20of%20FOQA%20Programs%20Among%20Small-Scale%20Operators%20-%20FAA%202012.md).

## Views

- FAA and EASA describe a feedback loop in which normal-operation data reveal drift and later monitoring checks corrections. FAA acknowledges the difficulty of valuing accidents that did not occur [FAA v1](../sources/AI%20security%20and%20control/2026-10-19/Flight%20Operational%20Quality%20Assurance%20-%20FAA%20AC%20120-82.md) [EASA v1](../sources/AI%20security%20and%20control/2026-10-19/Enhanced%20implementation%20of%20FDM%20programmes%20-%20EASA%20NPA%202024-02.md).
- GAO identifies enforcement, employment discipline, public disclosure and civil discovery as distinct barriers; the report does not isolate the effect of any later protection [GAO v1](../sources/AI%20security%20and%20control/2026-10-19/Efforts%20to%20Implement%20Flight%20Operational%20Quality%20Assurance%20Programs%20-%20GAO%201997.md).

## Contradictions

The inspected 2018 ICAO recommendation and the newer Transport Canada description refer to different editions. Mandatory programmes, voluntary sharing and regulator collection restrictions are separate institutional choices.

## Key numbers

- 57 existing plus 12 new estimated respondents in FAA's 2026 notices; 57 operator rows in the separate February 2021 roster [FAA notices f1](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20information%20collection%20renewal%20-%20FAA%202026.md) [roster f1](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20Participants%20-%20FAA%20February%202021.md).
- 5,194 flights and 53 monthly observations in the single-fleet feedback study; neither is an accident denominator [Lowe et al. f1](../sources/AI%20security%20and%20control/2026-10-19/Perceptions%20and%20Efficacy%20of%20FOQA%20Programs%20Among%20Small-Scale%20Operators%20-%20FAA%202012.md).

## Open questions

## Gaps

Current national flight-share coverage, full capture distributions, independently verified remediation and causal accident effects remain missing. The latest underlying ICAO amendment and Canada's Interim Order 4 were not independently read in these source notes.

## Sources

- [ORO.AOC.130 Flight data monitoring — aeroplanes, with AMC and GM (Easy Access Rules for Air Operations, Revision 24)](../sources/AI%20security%20and%20control/2026-10-19/Flight%20data%20monitoring%20-%20EASA%20ORO.AOC.130%20and%20AMC%20GM.md) · tier 1 · standard · 2026
- [Flight Operational Quality Assurance](../sources/AI%20security%20and%20control/2026-10-19/Flight%20Operational%20Quality%20Assurance%20-%20FAA%20AC%20120-82.md) · tier 1 · report · 2004
- [14 CFR §13.401 — Flight Operational Quality Assurance Program: Prohibition against use of data for enforcement purposes](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20enforcement%20protections%20-%2014%20CFR%2013.401.md) · tier 1 · legislation · 2001
- [Designation of Flight Operational Quality Assurance Information as Protected from Public Disclosure Under 14 CFR Part 193](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20public%20disclosure%20designation%20-%20FAA%20Order%208000.81.md) · tier 1 · standard · 2003
- [Perceptions and Efficacy of Flight Operational Quality Assurance (FOQA) Programs Among Small-Scale Operators](../sources/AI%20security%20and%20control/2026-10-19/Perceptions%20and%20Efficacy%20of%20FOQA%20Programs%20Among%20Small-Scale%20Operators%20-%20FAA%202012.md) · tier 1 · report · 2012

- [2009 Annual C-FOQA Statistical Summary Report](../sources/AI%20security%20and%20control/2026-10-19/2009%20Annual%20C-FOQA%20Statistical%20Summary%20Report.md) · tier 2 · report
- [Aviation Safety: Efforts to Implement Flight Operational Quality Assurance Programs](../sources/AI%20security%20and%20control/2026-10-19/Efforts%20to%20Implement%20Flight%20Operational%20Quality%20Assurance%20Programs%20-%20GAO%201997.md) · tier 2 · report · 1997
- [Regular update of the air operations rules — Enhanced implementation of FDM programmes and miscellaneous amendments](../sources/AI%20security%20and%20control/2026-10-19/Enhanced%20implementation%20of%20FDM%20programmes%20-%20EASA%20NPA%202024-02.md) · tier 2 · report · 2024
- [Annex 6 — Operation of Aircraft, Part I — International Commercial Air Transport — Aeroplanes, Eleventh Edition](../sources/AI%20security%20and%20control/2026-10-19/Flight%20data%20analysis%20requirements%20-%20ICAO%20Annex%206%20Part%20I%202018.md) · tier 2 · standard · 2018
- [Advisory Circular (AC) No. 700-068 — Flight Data Monitoring (FDM) Program](../sources/AI%20security%20and%20control/2026-10-19/Flight%20Data%20Monitoring%20Program%20-%20Transport%20Canada%20AC%20700-068.md) · tier 2 · report · 2026
- [Agency Information Collection Activities: Requests for Comments; Clearance of a Renewed Approval of Information Collection: Flight Operations Quality Assurance (FOQA) Program](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20information%20collection%20renewal%20-%20FAA%202026.md) · tier 3 · webpage · 2026
- [FOQA Participants as of 02/23/2021](../sources/AI%20security%20and%20control/2026-10-19/FOQA%20Participants%20-%20FAA%20February%202021.md) · tier 3 · dataset · 2021
- [Annex 19 — Safety Management, Second Edition: Appendix 3, Principles for the protection of safety data, safety information and related sources](../sources/AI%20security%20and%20control/2026-10-19/Safety%20data%20protections%20-%20ICAO%20Annex%2019%20Appendix%203.md) · tier 2 · standard · 2016