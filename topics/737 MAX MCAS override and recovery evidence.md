---
type: topic
title: "737 MAX MCAS override and recovery evidence"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# 737 MAX MCAS override and recovery evidence

**Scope.** Original and revised MCAS authority, pilot interruption, persistent disabling, recovery constraints, assessment assumptions and disputed accident reconstructions. These are aviation precedents for [[Automation transparency and manual fallback]], [[Regulatory change control for safety-critical systems]] and [[Product recalls and safety-stop implementation]].

**Read this first.** This topic organizes library source notes. Technical specifications, recorded actions, inferred switch times and investigators' counterfactual judgments retain their different status. A recorder interval does not establish a continuously available recovery window.

## Overview

- **Original electric counter-trim interrupted MCAS and could be followed by another command.** KNKT distinguishes this five-second reset from pedestal cutout, which removed both automatic and electric trim power ([KNKT f2–f4](../sources/AI%20security%20and%20control/2026-10-19/Lion%20Air%20610%20-%20KNKT%20final%20report%202019.md)).
- **Cutout could prevent a command without restoring an already mistrimmed aircraft.** EAIB reconstructs no stabilizer motion following the third command on ET302, followed later by restoration of electric power and another MCAS activation ([EAIB f5–f7](../sources/AI%20security%20and%20control/2026-10-19/Ethiopian%20Airlines%20302%20-%20EAIB%20final%20report%202022.md)).
- **Lead and participating investigators disagree about recoverability and causal emphasis.** EAIB emphasizes repetitive uncommanded MCAS; NTSB and BEA also identify thrust, residual mistrim, workload and crew coordination ([EAIB v1](../sources/AI%20security%20and%20control/2026-10-19/Ethiopian%20Airlines%20302%20-%20EAIB%20final%20report%202022.md); [NTSB v1–v3](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20US%20comments%20on%20draft%20final%20report%202022.md); [BEA v1–v3](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20BEA%20comments%20on%20the%20final%20report.md)).
- **The 2020 remedy changed both the system and its operating procedures.** FAA specifies command limits, normal two-sensor comparison, preserved column maneuvering capability and ground/simulator training; its sensor-failure exception remains important ([FAA review f2–f8](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20review%20November%202020.md); [FAA AD f2–f8](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20AD%202020-24-02.md)).

## Facts

### Installed authority and the meaning of an override

- KNKT finds that original MCAS used a single AOA sensor, bypassed aft-column cutout, could reset after five seconds and had expanded low-speed stabilizer authority from 0.6 to 2.5 degrees. Pedestal cutout retained manual wheels while removing electric assistance; the preceding LNI043 crew successfully used it. These are system and case findings, without a universal recovery deadline ([KNKT f1–f7, f12](../sources/AI%20security%20and%20control/2026-10-19/Lion%20Air%20610%20-%20KNKT%20final%20report%202019.md)).
- NTSB's 2019 safety assessment says Boeing injected trim malfunction without simulating initiating failure modes and their combined stick-shaker/IAS/ALT alerts; observed responses did not match assessment assumptions. This is an examination of test scope using then-available evidence, rather than a final accident-causation ruling ([NTSB assessment f2–f4](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20-%20NTSB%20safety%20assessment%20and%20pilot%20response%20assumptions%202019.md)).
- The November 7, 2018 emergency AD required revised procedures. Its corrected December reprint tells crews to keep cutout selected for the remainder of the flight and permits electric counter-trim before cutout and manual trim before or after. Emergency issuance, general effectiveness and corrected publication are separate dates ([FAA 2018 AD f1–f9](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20post-Lion-Air%20instructions%20-%20FAA%20AD%202018-23-51.md)).

### ET302 reconstruction and evidential access

- EAIB says neither cutout positions nor MCAS activation had discrete recorded parameters. It reconstructs initial activation at 05:40:00 UTC, approximate cutout at 05:40:38, no motion from a subsequent command, restored power by 05:43:11 and another activation at 05:43:21. Its recorder end at about 05:43:44 gives elapsed intervals, not a proved loss-of-control instant ([EAIB f1–f8](../sources/AI%20security%20and%20control/2026-10-19/Ethiopian%20Airlines%20302%20-%20EAIB%20final%20report%202022.md)).
- BEA reports that the second counter-trim interrupted MCAS but left the first activation's mistrim. Its timing reconstruction differs from EAIB's approximate cutout endpoint; its final comments also had to be consulted separately because the linked appendix lacked the requested final version ([BEA f1–f3](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20BEA%20comments%20on%20the%20final%20report.md)).
- NTSB's draft-report comments state that its team did not participate in postaccident human-performance interviews. The evidence does not explain why switches returned to NORMAL, and dissemination through Logipad does not establish understanding ([NTSB draft comments f1–f4](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20US%20comments%20on%20draft%20final%20report%202022.md)).
- NTSB's January 2023 response says the final report linked an outdated comment version and that its latest response supplements the earlier comments. It identifies a November 10, 2018 multi-operator message and a December 2, 2019 specialist-report delivery as separate records disputed in the final report ([NTSB final response f1–f4](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20NTSB%20response%20to%20final%20report%202023.md)).

### Revised design and return-to-service gates

- FAA's November 2020 review specifies one MCAS activation per sensed high-AOA event, a cumulative command limit and an independent maximum-command safeguard preserving maneuvering by column alone. Normal sensor comparison disables MCAS/Speed Trim above the stated disagreement threshold; after detected electrical failure it can still operate from the remaining valid signal ([FAA review f2–f6](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20review%20November%202020.md)).
- AD 2020-24-02 requires software replacement and other listed work before further flight, including AFM revision, sensor tests and a readiness flight. Its runaway checklist adds thrust/airspeed control, counter-trim, conditional cutout and manual-trim notes about two-pilot effort and reduced airloads. November 20 effectiveness does not establish an airline's actual restart ([FAA 2020 AD f1–f8](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20AD%202020-24-02.md)).

## Views

- NTSB recommends validating pilot-response assumptions with the combined cockpit effects of initiating failures; diagnostic-tool standards and broader assessment changes are recommendations rather than implementation evidence ([NTSB assessment v1–v3](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20-%20NTSB%20safety%20assessment%20and%20pilot%20response%20assumptions%202019.md)).
- KNKT rejects allowing the design to become hazardous when crews fail to respond exactly as assumed, while also identifying alternative interventions and nine interacting contributing factors ([KNKT v1–v2](../sources/AI%20security%20and%20control/2026-10-19/Lion%20Air%20610%20-%20KNKT%20final%20report%202019.md)).
- NTSB considers appropriate thrust reduction and sufficient counter-trim potentially recoverable and insists that design mitigation must account for expected human behavior. BEA agrees MCAS contributed but criticizes the exclusive causal framing and distribution without verified understanding ([NTSB v1–v3](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20US%20comments%20on%20draft%20final%20report%202022.md); [BEA v1–v4](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20BEA%20comments%20on%20the%20final%20report.md)).
- FAA accepts the revised design/procedure/maintenance package and states a goal of avoiding dependence on timely non-normal procedures. These are regulatory judgments, without a numerical residual-risk confidence interval ([FAA review v1–v2](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20review%20November%202020.md)).

## Contradictions

- EAIB's broad unrecoverability framing is disputed by BEA and NTSB; agreement about MCAS's contribution does not resolve the crew-performance counterfactual ([EAIB v1](../sources/AI%20security%20and%20control/2026-10-19/Ethiopian%20Airlines%20302%20-%20EAIB%20final%20report%202022.md); [BEA v1–v3](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20BEA%20comments%20on%20the%20final%20report.md); [NTSB v1–v3](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20US%20comments%20on%20draft%20final%20report%202022.md)).
- NTSB's foreign-object explanation for erroneous AOA, described as most likely a bird, differs from EAIB's electrical/heater explanation; it is a technical inference, not direct observation ([NTSB final response v1](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20NTSB%20response%20to%20final%20report%202023.md)).

## Key numbers

- KNKT: 9 minutes 21 seconds from first MCAS activation to DFDR end on JT610; EAIB: about 38 seconds from first activation to inferred initial cutout on ET302. Neither interval is a validated recovery window ([KNKT f8–f11](../sources/AI%20security%20and%20control/2026-10-19/Lion%20Air%20610%20-%20KNKT%20final%20report%202019.md); [EAIB f4–f8](../sources/AI%20security%20and%20control/2026-10-19/Ethiopian%20Airlines%20302%20-%20EAIB%20final%20report%202022.md)).
- Revised normal AOA disagreement threshold: greater than 5.5 degrees for a specified duration; the cited FAA passage does not disclose that duration ([FAA review f4–f5](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20review%20November%202020.md)).

## Open questions

No directly matching existing Q-note was identified in the targeted search. Neighboring topics in Scope retain the broader oversight questions.

## Gaps

Original switch-state telemetry, a uniform recovery-margin estimate and proof of comprehension by each accident pilot are absent. Revised requirements and regulatory acceptance do not supply fleet-wide compliance or measured post-remedy failure rates.

## Sources
- [Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20-%20NTSB%20safety%20assessment%20and%20pilot%20response%20assumptions%202019.md) · tier 1 · report · 2019
- [Airworthiness Directives; The Boeing Company Airplanes (AD 2018-23-51), corrected republication](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20post-Lion-Air%20instructions%20-%20FAA%20AD%202018-23-51.md) · tier 1 · standard · 2018
- [Airworthiness Directives; The Boeing Company Airplanes (AD 2020-24-02)](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20AD%202020-24-02.md) · tier 1 · standard · 2020
- [Summary of the FAA’s Review of the Boeing 737 MAX: Return to Service of the Boeing 737 MAX Aircraft](../sources/AI%20security%20and%20control/2026-10-19/737%20MAX%20return%20to%20service%20-%20FAA%20review%20November%202020.md) · tier 1 · report · 2020
- [BEA Comments on the Final Report: Accident to the Boeing 737 Registered ET-AVJ and Operated by Ethiopian Airlines on 10 March 2019 near Bishoftu](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20BEA%20comments%20on%20the%20final%20report.md) · tier 1 · webpage
- [National Transportation Safety Board Response to Final Aircraft Accident Investigation Report: Ethiopian Airlines Flight 302, Boeing 737-8 MAX, ET-AVJ, Ejere, Ethiopia, March 10, 2019](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20NTSB%20response%20to%20final%20report%202023.md) · tier 1 · report · 2023
- [US Comments on Draft Aircraft Accident Investigation Report: Ethiopian Airlines Flight 302, Boeing 737-8 MAX, ET-AVJ, Ejere, Ethiopia, March 10, 2019](../sources/AI%20security%20and%20control/2026-10-19/ET302%20-%20US%20comments%20on%20draft%20final%20report%202022.md) · tier 1 · report · 2022
- [Investigation Report on Accident to the B737-MAX8 Reg. ET-AVJ Operated by Ethiopian Airlines, 10 March, 2019](../sources/AI%20security%20and%20control/2026-10-19/Ethiopian%20Airlines%20302%20-%20EAIB%20final%20report%202022.md) · tier 1 · report · 2022
- [Aircraft Accident Investigation Report: PT. Lion Mentari Airlines, Boeing 737-8 (MAX); PK-LQP, Tanjung Karawang, West Java, Republic of Indonesia, 29 October 2018](../sources/AI%20security%20and%20control/2026-10-19/Lion%20Air%20610%20-%20KNKT%20final%20report%202019.md) · tier 1 · report · 2019

