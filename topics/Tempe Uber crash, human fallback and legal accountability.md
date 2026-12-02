---
type: topic
title: "Tempe Uber crash, human fallback and legal accountability"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Tempe Uber crash, human fallback and legal accountability

**Scope.** The 2018 Tempe fatal crash: ADS detection/action timing, human fallback, permit suspension, corporate charging review and the safety driver's indictment, plea and sentence. [[Autonomous-vehicle incident reporting and permit enforcement]] covers broader reporting and authorization schemes; [[Automation transparency and manual fallback]] covers intervention design evidence.

**Read this first.** This topic organizes the library source notes read by the organizer and parallel readers. Primary documents were not reopened in this pass; source-specific reading limits, dates, attribution and uncertainty remain attached to the claims.

## Overview

- **NTSB reconstructs a failure across system design and human fallback.** First detection preceded collision recognition, emergency braking functions were disabled in autonomous operation, and operator braking began after impact ([NTSB 2019 f2-f6](../sources/AI%20security%20and%20control/2026-10-19/NTSB%20Tempe%20Uber%20crash%20-%20HAR-19-03.md)).
- **The corporate decision and driver prosecution are separate records.** Polk found no basis for corporate criminal liability on the referral; Vasquez was later indicted for negligent homicide ([Polk 2019 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Yavapai%20charging%20decision%20on%20Uber%20-%20March%202019.md), [indictment 2020 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Negligent%20homicide%20indictment%20August%202020.md)).
- **The eventual plea and sentence were for endangerment.** The negotiated class-6 undesignated charge and three-year supervised probation differ from the original homicide allegation ([plea 2023 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Endangerment%20plea%20agreement%20July%202023.md), [order 2023 f1-f4](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Tempe%20crash%20indictment%20plea%20and%20sentencing.md)).

## Facts

### Permit suspension

- Governor Ducey's March 26, 2018 letter directed ADOT to suspend Uber's autonomous testing and operation on Arizona public roads, eight days after the fatal Tempe crash. The one-page letter acknowledged the continuing investigation and specified no end date or reinstatement criteria; that absence does not characterize all later correspondence ([Ducey 2018 f1–f2](../sources/AI%20security%20and%20control/2026-10-19/Arizona%20governor%20suspends%20Uber%20autonomous%20testing%20-%20March%2026%202018.md)).

### Crash reconstruction and fallback design

- NTSB's Tempe investigation separates first detection 5.6 seconds before impact from collision-imminent recognition 1.2 seconds before impact. Uber's ADS initially suppressed action without alerting the operator, while Volvo's independent warning/emergency-braking functions were disabled during autonomous operation. Operator braking began 0.7 seconds after impact. These are reconstructed event/design findings, distinct from criminal liability and manufacturer counterfactual simulations ([NTSB 2019 f2–f6](../sources/AI%20security%20and%20control/2026-10-19/NTSB%20Tempe%20Uber%20crash%20-%20HAR-19-03.md)).

### Driver charging plea and sentence

- Vasquez's July 28, 2023 negotiated plea amended the charge to class 6 undesignated, non-dangerous, non-repetitive endangerment and stipulated supervised probation. The principal stipulation read does not set the later order's three-year duration, and undesignated status is not a final misdemeanor designation ([MCAO/Vasquez 2023 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Endangerment%20plea%20agreement%20July%202023.md)).
- The August 27, 2020 grand-jury indictment charged Vasquez with class 4 negligent homicide over the March 18, 2018 death; the September 15 announcement and not-guilty arraignment were later events. This is an allegation, not the eventual offense of conviction ([Maricopa grand jury/MCAO 2020 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Negligent%20homicide%20indictment%20August%202020.md)).
- The amended sentencing order records a plea to undesignated endangerment and three years of supervised probation beginning July 28, 2023. Its September signature/filing dates do not move the hearing or probation start. Interim misdemeanor treatment has specified felony exceptions; no later final designation order was found in the source-note reading ([Maricopa Superior Court 2023 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Tempe%20crash%20indictment%20plea%20and%20sentencing.md)).

### Corporate charging review

- Yavapai County Attorney Polk's March 4, 2019 letter found no basis for Uber corporation's criminal liability on the referred evidence and returned the case for further charging review. This corporate nonprosecution decision was neither a judicial acquittal nor a finding that the human driver lacked liability or Uber's safeguards were adequate ([Polk 2019 f1–f2](../sources/AI%20security%20and%20control/2026-10-19/Yavapai%20charging%20decision%20on%20Uber%20-%20March%202019.md)).

## Views

## Contradictions

## Key numbers

Numbers retain their unit, population, period and status in Facts.

## Open questions

## Gaps

- No later final designation order or complete reinstatement correspondence was found in the source-note readings. Investigation findings, prosecution choices and civil responsibility answer different questions.

## Sources
- [Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018](../sources/AI%20security%20and%20control/2026-10-19/NTSB%20Tempe%20Uber%20crash%20-%20HAR-19-03.md) · tier 1 · report · 2019

- [Governor Ducey letter to Uber suspending autonomous-vehicle testing and operation in Arizona](../sources/AI%20security%20and%20control/2026-10-19/Arizona%20governor%20suspends%20Uber%20autonomous%20testing%20-%20March%2026%202018.md) · tier 3 · report · 2018
- [State of Arizona v. Rafael Stuart Vasquez aka Rafaela Vasquez: Plea Agreement, July 28, 2023](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Endangerment%20plea%20agreement%20July%202023.md) · tier 3 · court-filing · 2023
- [State of Arizona v. Rafael Stuart Vasquez: Indictment, August 27, 2020](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Negligent%20homicide%20indictment%20August%202020.md) · tier 3 · court-filing · 2020
- [State of Arizona v. Rafael Stuart Vasquez: Amended Sentencing Order (Supervised Probation)](../sources/AI%20security%20and%20control/2026-10-19/State%20v%20Vasquez%20-%20Tempe%20crash%20indictment%20plea%20and%20sentencing.md) · tier 2 · judgment · 2023
- [Re: Rafael Vasquez / Uber Corporation, Tempe Police Department #2018-32694](../sources/AI%20security%20and%20control/2026-10-19/Yavapai%20charging%20decision%20on%20Uber%20-%20March%202019.md) · tier 3 · report · 2019