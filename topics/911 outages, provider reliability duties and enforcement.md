---
type: topic
title: "911 outages, provider reliability duties and enforcement"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# 911 outages, provider reliability duties and enforcement

**Scope.** US emergency-call outages and their technical causes, carrier/subcontractor responsibility, PSAP notification, reliability rules and follow-through. [[Cyber incident notification clocks and enforcement]] covers broader cyber reporting; [[Shared-provider compromise and cascading service failure]] covers common dependencies; [[Emergency call abuse, automated threats and TDoS]] covers malicious call traffic.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. Failed calls, affected users, PSAPs and injuries are different units. A proposed forfeiture, negotiated settlement, required plan and verified implementation are different outcomes. Historical rules do not establish the current certification cadence.

## Overview

- **Redundancy can exist without prompt failover or independent paths.** FCC's 2014 report documents ineffective alarms and delayed manual switchover; Nebraska's later findings identify shared facilities and long-unrepaired route diversity [FCC 2014 f3–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20April%202014%20multistate%20911%20outage%20report.md) [Nebraska PSC f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nebraska%20PSC%20-%20Lumen%20911%20outage%20investigation%20findings%202025.md).
- **Outsourcing preserves carrier responsibility in the cited settlements.** Intrado and Lumen accept notification/reliability responsibility despite subcontractor failures [Intrado 2015 f3–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20April%202014%20outage%20settlement%202015.md) [Lumen 2021 f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20September%202020%20outage%20consent%20decree%202021.md).
- **Notification adoption and compliance dates differ.** The November 2022 harmonization order has a separate April 15, 2025 effective/compliance notice [FCC 2022 f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202022%20-%20911%20outage%20notification%20harmonization.md) [FCC notice f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202024%20-%20April%202025%20outage%20reporting%20compliance%20date.md).

- **FirstNet's early account and later regulatory chronology time different endpoints.** Its February 29, 2024 statement gives approximate subscriber impact/restoration and requests an AT&T after-action assessment, without proving receipt or completed corrective work ([Wassel f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FirstNet%20Authority%20-%20February%202024%20outage%20update.md)).

## Facts

### Incident mechanisms and impacts

- FCC's 2014 investigation reports over 11 million people exposed, 81 PSAPs and over 6,600 undelivered calls. A routing log-counter limit, minor-only alarms and delayed Miami failover explain the loss; another PSAP could share the failed routing centre [FCC 2014 f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20April%202014%20multistate%20911%20outage%20report.md).
- FCC's 2018 CenturyLink report describes almost 37 hours of transport disruption and at least 886 undelivered 911 calls, including an approximate 800-call component. Four malformed packets circulated through an unused management channel; initial generation remained unexplained [FCC 2018 report f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20CenturyLink%20December%202018%20outage%20report.md).
- Intrado's 2020 event lasted 18:30–19:47 ET on September 28, affected ten states and over 2,000 calls. A new traffic-manager synchronization condition overwrote production DNS configuration; prior tests missed it [Intrado 2021 decree f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20September%202020%20outage%20consent%20decree%202021.md).
- Lumen's companion decree describes blank-config devices synchronizing into production and unrepresentative vendor tests. Its seven-state/thousands-of-calls account overlaps Intrado's event and must not be added as an independent total [Lumen 2021 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20September%202020%20outage%20consent%20decree%202021.md).
- FCC's Lumen NAL separates February 2022 South Dakota exposure with no reported failed calls from North Dakota's 413 failed calls, including 49 tests and 364 consumer calls. The latter event has multiple phases, maintenance error and third-party transport dependencies [Lumen NAL f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20February%202022%20outages%20proposed%20forfeiture%202023.md).
- Nebraska PSC's January 2025 final findings identify insufficient diversity in August 2023, a long-standing unfinished temporary repair in April 2024, and four links converging in one Houston facility in July 2024. Closing the investigation imposed no specified fine [Nebraska PSC f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nebraska%20PSC%20-%20Lumen%20911%20outage%20investigation%20findings%202025.md).

- FirstNet's preliminary February 29 account says some subscribers were affected about three hours and restored around 05:00 CST on February 22. That approximation differs from the FCC's later infrastructure clock; the announced task force and requested contract assessment do not establish delivered findings or verified remediation ([Wassel 2024 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FirstNet%20Authority%20-%20February%202024%20outage%20update.md)).

### Legal dispositions and remediation status

- Intrado's April 2015 order requires $1.4 million and records an admission of late PSAP notice. Its 83-PSAP account differs from the earlier technical report's 81 [Intrado 2015 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20April%202014%20outage%20settlement%202015.md).
- CenturyLink's December 2020 decree requires $500,000 for the narrower direct-delivery case involving 11 Arizona calls. It expressly disclaims a Commission legal finding of rule compliance/noncompliance; no payment receipt was read [CenturyLink 2020 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20CenturyLink%20December%202018%20outage%20settlement%202020.md).
- Intrado's December 2021 decree requires $1.75 million and future testing/notification-plan reviews and reports. Those deadlines do not establish completion [Intrado 2021 f5–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20September%202020%20outage%20consent%20decree%202021.md).
- Lumen's companion December 2021 order requires $3.8 million and accepts carrier responsibility despite subcontractors; the text does not establish payment or successful retesting [Lumen 2021 f4–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20September%202020%20outage%20consent%20decree%202021.md).
- FCC's October 2023 NAL proposes $867,000, partly based on 364 failed consumer calls and 11 untimely notices. It permits response/reduction requests and is not a final paid penalty [Lumen NAL f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20February%202022%20outages%20proposed%20forfeiture%202023.md).

### Rules, implementation dates and advice

- The 2013 reliability order specifies circuit diversity, backup power and diverse monitoring for covered providers. Its 24/72-hour full-office-load power benchmarks and historical annual attestations have defined scope and permitted alternatives [FCC 2013 f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202013%20-%20Improving%20911%20reliability.md).
- The November 2022 order harmonizes qualifying outage notices across covered and originating providers: notice within 30 minutes of discovery, including contractor discovery, and updates within two hours of first notice, with partial information supplied promptly [FCC 2022 f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202022%20-%20911%20outage%20notification%20harmonization.md).
- FCC's December 2024 notice records OMB approval on November 5, publication on December 16 and April 15, 2025 compliance for relevant rules. Annual contact verification differs from network certification [FCC effective-date notice f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202024%20-%20April%202025%20outage%20reporting%20compliance%20date.md).
- FCC's November 2024 best-practice notice republishes identified change/back-out, representative-test, monitoring and contractor-oversight practices after the AT&T outage. Its prevention/mitigation assessment is an engineering counterfactual, not measured effectiveness or a penalty [FCC advice f1–f3/v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Network%20reliability%20best%20practices%20after%20AT%26T%20outage%20November%202024.md).

## Views

- FCC emphasizes end-to-end accountability, actionable early notice and testing representative of production; it does not provide causal estimates of rule or penalty effectiveness [FCC 2014 v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20April%202014%20multistate%20911%20outage%20report.md) [FCC 2022 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202022%20-%20911%20outage%20notification%20harmonization.md).
- Nebraska PSC favours geographically diverse connections, improved contract penalties and potential procurement changes, without establishing those measures were completed [Nebraska PSC v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nebraska%20PSC%20-%20Lumen%20911%20outage%20investigation%20findings%202025.md).

## Contradictions

The 2014 technical report counts 81 PSAPs and the 2015 Intrado instrument 83; the source notes do not resolve the difference. Later notification rules must not be applied retrospectively to earlier incidents [FCC 2014 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20April%202014%20multistate%20911%20outage%20report.md) [Intrado 2015 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20April%202014%20outage%20settlement%202015.md).

## Key numbers

- 364 consumer calls excludes 49 carrier tests from North Dakota's 413 failed calls [Lumen NAL f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20February%202022%20outages%20proposed%20forfeiture%202023.md).
- April 15, 2025 is the relevant notification effective/compliance date, separate from November 2022 adoption [FCC notice f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202024%20-%20April%202025%20outage%20reporting%20compliance%20date.md).

## Open questions

## Gaps

Current 2026 certification changes, final NAL disposition, actual remittances, public compliance reports, failed-call denominators and verified corrective retests remain incomplete. FirstNet's preliminary account is now included; the final AT&T assessment, task-force findings and verified corrective retests remain unprovided by that source.

## Sources

- [April 2014 Multistate 911 Outage: Cause and Impact — Report and Recommendations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20April%202014%20multistate%20911%20outage%20report.md) · tier 1 · report · 2014
- [December 27, 2018 CenturyLink Network Outage Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20CenturyLink%20December%202018%20outage%20report.md) · tier 1 · report · 2019
- [In the Matter of Intrado Safety Communications, Inc. — Order and Consent Decree](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20September%202020%20outage%20consent%20decree%202021.md) · tier 1 · judgment · 2021
- [In the Matter of Lumen Technologies, Inc. — Notice of Apparent Liability for Forfeiture](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20February%202022%20outages%20proposed%20forfeiture%202023.md) · tier 1 · judgment · 2023
- [Improving 911 Reliability; Reliability and Continuity of Communications Networks, Including Broadband Technologies — Report and Order](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202013%20-%20Improving%20911%20reliability.md) · tier 1 · legislation · 2013
- [Amendments to Part 4 of the Commission’s Rules Concerning Disruptions to Communications; Improving 911 Reliability; New Part 4 — Second Report and Order](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202022%20-%20911%20outage%20notification%20harmonization.md) · tier 1 · legislation · 2022
- [Order Issuing Findings and Closing Investigation — Lumen 911 outages of August 2023, April 2024 and July 2024](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nebraska%20PSC%20-%20Lumen%20911%20outage%20investigation%20findings%202025.md) · tier 1 · report · 2025
- [In the Matter of CenturyLink, Inc. — Order and Consent Decree concerning the December 2018 transport outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20CenturyLink%20December%202018%20outage%20settlement%202020.md) · tier 2 · judgment · 2020
- [In the Matter of Intrado Communications Inc. — Order and Consent Decree concerning the April 2014 911 outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Intrado%20April%202014%20outage%20settlement%202015.md) · tier 2 · judgment · 2015
- [In the Matter of CenturyLink, Inc. nka Lumen Technologies, Inc. — Order and Consent Decree](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Lumen%20September%202020%20outage%20consent%20decree%202021.md) · tier 2 · judgment · 2021
- [Public Safety and Homeland Security Bureau Encourages Communications Service Providers to Implement Important Network Reliability Best Practices](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%20-%20Network%20reliability%20best%20practices%20after%20AT%26T%20outage%20November%202024.md) · tier 2 · report · 2024
- [Public Safety and Homeland Security Bureau Announces April 15, 2025 Effective and Compliance Date for Certain Rules Governing Reporting of 911 and 988 Service Outages](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202024%20-%20April%202025%20outage%20reporting%20compliance%20date.md) · tier 3 · report · 2024
- [Update on February 22 Network Outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FirstNet%20Authority%20-%20February%202024%20outage%20update.md) · tier 3 · post · 2024
