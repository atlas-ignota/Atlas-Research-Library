---
type: topic
title: "Payment and settlement infrastructure outages and recovery"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Payment and settlement infrastructure outages and recovery

**Scope.** Payment and securities-settlement continuity: PFMI targets, cyber-integrity constraints, TARGET shared failures, Visa's partial failure and ICBC's loss of clearing access. [[Regulation SCI systems oversight and enforcement]] covers the US systems regime; [[Third-party service exits and continuity of customer state]] covers exits/state; [[Shared infrastructure suppliers and fallback capacity]] covers wider substitution.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. FMI standards do not automatically apply in full to every broker or participant. Operational recovery, accurate books, completed settlement and annual availability measure different endpoints.

## Overview

- **RBS's technical availability did not establish usable, correct banking service.** The FCA distinguishes incorrect balances, login failures and channel-specific restoration, with rollback test fidelity a separate preceding failure. [FCA 2014 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/RBS%20IT%20Incident%20-%20Tested%20Rollback%20and%20Functional%20Recovery.md)

- **A partial failure can defeat an all-instances-down recovery assumption.** The FCA reports over seven hours to build Raphaels' standby against a four-hour objective after two of seven processor instances failed; a later qualified compliance assessment is a different endpoint. [FCA 2019 f2-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Raphaels%20Bank%20-%20Recovery%20Assumptions%20and%20Remediation%20Assessment.md)

- **PFMI separates two-hour critical-operation resumption from day-end settlement.** Cyber guidance adds safe-resumption judgment and contingency planning when the target is missed [PFMI f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Principles%20for%20financial%20market%20infrastructures%20-%20recovery%20objective%202012.md) [cyber guidance f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Guidance%20on%20cyber%20resilience%20for%20financial%20market%20infrastructures%20-%202016.md).
- **Readiness self-reports do not demonstrate observed recovery.** A voluntary 37-FMI assessment identifies plan gaps without collecting policy documents or institution-specific supervisory results [assessment f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CPMI-IOSCO%20cyber%20resilience%20implementation%20assessment%20-%202022.md).
- **TARGET's 2025 failure exposes shared hardware and constrained contingency.** ECB's detailed timeline separates affected services, recovery decisions, reopened channels and later payment completion [post-mortem f1–f9](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%2027%20February%202025%20-%20post-mortem%20report.md).
- **Connectivity can recover before complete records or normal transactions.** SEC findings show ICBC's incomplete manual books, while Visa's own incident letter counts failed attempts including retries [SEC f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/SEC%20ICBC%20Financial%20Services%20ransomware%20records%20order%20-%20December%202024.md) [Visa f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Visa%20Europe%201%20June%202018%20disruption%20-%20letter%20to%20Treasury%20Committee.md).

## Facts

### Targets, integrity and readiness

- The FCA's RBS final notice documents untested rollback of the deployed patched version and unrepresentative queue tests before the June 2012 batch incident. Technically available Digital Banking still gave incorrect balances and intermittent login failures; Ulster Bank NI's twenty-day impairment ends July 9 and is channel-specific. The FCA judges incident response satisfactory despite earlier control/audit failures. This bank-service comparator supplies no common FMI outage duration. [FCA 2014 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/RBS%20IT%20Incident%20-%20Tested%20Rollback%20and%20Functional%20Recovery.md)

- The FCA's Raphaels Bank final notice documents a December 24, 2015 outsourced-processing incident lasting over eight hours, affecting 3,367 customers and declining 5,356 attempted transactions worth GBP 558,400. Building standby took over seven hours against a four-hour objective because the plan assumed all seven instances failed, while two had failed. The later December 2017 Skilled Person finding concerns qualified control compliance, without a disclosed timed partial-failure recovery retest. [FCA 2019 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Raphaels%20Bank%20-%20Recovery%20Assumptions%20and%20Remediation%20Assessment.md)

- PFMI Principle 17 requires design for critical IT resumption within two hours and settlement by day-end, with secondary sites, transaction-status certainty and disruption testing. This is normative FMI text [PFMI f1–f4/v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Principles%20for%20financial%20market%20infrastructures%20-%20recovery%20objective%202012.md).
- The 2016 cyber guidance retains the two-hour objective, safe-resumption judgment, planning for a missed objective and a separate twelve-month concrete-plan deadline. It does not advise reconnecting corrupted systems to meet a clock [cyber guidance f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Guidance%20on%20cyber%20resilience%20for%20financial%20market%20infrastructures%20-%202016.md).
- The 2022 assessment uses voluntary information from 37 FMIs in 29 jurisdictions as of February 10, 2021. It finds small unquantified groups lacking adequate plans; anonymous responses and absence of requested policy documents limit verification [assessment f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CPMI-IOSCO%20cyber%20resilience%20implementation%20assessment%20-%202022.md).

### TARGET failure and follow-through

- The June 2025 operational slides separate February 27 T2 slowing at 10:15–11:45, full interruption 11:45–18:10 and early ECONS II activation. Their recovery-start/site description differs from the later post-mortem; May 5 is a separate shorter event [operational slides f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ECB%20T2%20operational%20matters%20-%2026%20June%202025.md).
- ECB's November post-mortem identifies simultaneous redundant-port failure, initially mistaken software diagnosis and service-specific onset/resumption. It reports 11,898 rejected messages and a missed contractual 60-minute site-recovery target, separate from PFMI's two-hour objective [post-mortem f1–f9](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%2027%20February%202025%20-%20post-mortem%20report.md).
- Lagarde's November letter identifies the Market Infrastructure Board review, 20 measures, vendor-redacted publication and planned external-audit coverage. It is an operator governance account rather than a published independent audit [ECB letter f1–f3/v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Lagarde%20to%20Ferber%20-%20TARGET%20incident%20review%20and%20external%20audit%20November%202025.md).
- ECB's 2025 annual report says most measures were implemented by Q4 2025, with some ongoing and an external assessment still future. Its 99.8% T2 annual availability is not an incident recovery-time result [annual report f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%20Annual%20Report%202025%20-%20February%20outage%20follow-up.md).

### ICBC access, fallback and records

- Reuters' November 2023 sources report a temporary $9-billion unsettled-trade obligation and manual USB transfer; the amount is neither a proven loss nor a quantified capital injection. Market-wide fail totals have no established ICBC causal share [Reuters f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICBC%20capital%20injection%20and%20unsettled%20Treasury%20trades%20-%20Reuters%20November%202023.md).
- Bank of England authors describe ICBC's disconnection, unavailable clearing access and client rerouting/backlog. Their substitutability assessment concerns the wider Treasury market, not restored service to every client [Bank paper f1–f2/v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Operational%20resilience%20in%20a%20macroprudential%20framework%20-%20ICBC%20clearing%20case.md).
- SEC's December 2024 order identifies a November 8, 2023–March 1, 2024 records/confirmation violation period, incomplete offline spreadsheets and client moves to other firms. It censures without a civil penalty in light of cooperation; the period is not a continuous all-trading outage [SEC order f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/SEC%20ICBC%20Financial%20Services%20ransomware%20records%20order%20-%20December%202024.md).

### Visa failure and supervisory action

- Visa's June 15, 2018 letter gives a June 1 14:35 BST–June 2 00:45 window, staged deactivation/recovery and 5.2 million failed European transaction attempts out of 51.2 million. Attempts include retries; partial switch failure prevented normal backup activation [Visa f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Visa%20Europe%201%20June%202018%20disruption%20-%20letter%20to%20Treasury%20Committee.md).
- The Bank of England's March 2019 action directs implementation and PwC progress assessment while explicitly disclaiming enforcement action or an implied breach. An expected final report is not evidence of receipt [Bank announcement f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Bank%20of%20England%20supervisory%20action%20on%20Visa%20outage%20-%20March%202019.md).
- PSR Direction 9 requires communication-plan remediation, participant-involving tests and periodic/event reports, with EY review dates in its recitals. It commenced May 31, 2019 and expired May 31, 2024; the full EY report and private assurance outcomes were not read [PSR direction f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PSR%20Specific%20Direction%209%20-%20Visa%20crisis%20communications%202019.md).

## Views

- CPMI-IOSCO warns replication can propagate corrupted data and recommends independent reconciliation, clean participant data and coordinated resumption [cyber guidance v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Guidance%20on%20cyber%20resilience%20for%20financial%20market%20infrastructures%20-%202016.md).
- ECB proposes aligned failover authority, expanded contingency capacity and tests with T2S unavailable. Its estimate of an earlier recovery decision is a counterfactual, not tested performance [post-mortem v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%2027%20February%202025%20-%20post-mortem%20report.md).
- PSR judges delayed Visa communications added avoidable disruption and requires clearer authority and exercises; this is a supervisory judgment rather than measured recovery improvement [PSR v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PSR%20Specific%20Direction%209%20-%20Visa%20crisis%20communications%202019.md).

## Contradictions

ECB's executive-summary outage labels, detailed service timeline and June slide site/recovery-start descriptions differ. Retain the scoped detailed timestamps and both descriptions instead of silently reconciling them [slides f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ECB%20T2%20operational%20matters%20-%2026%20June%202025.md) [post-mortem f1–f4 and methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%2027%20February%202025%20-%20post-mortem%20report.md).

## Key numbers

- Two-hour critical-operation objective and day-end settlement endpoint are separate [PFMI f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Principles%20for%20financial%20market%20infrastructures%20-%20recovery%20objective%202012.md).
- 37 voluntarily reporting FMIs, not a census or observed incident sample [assessment f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CPMI-IOSCO%20cyber%20resilience%20implementation%20assessment%20-%202022.md).
- Visa: 5.2 million failed attempts out of 51.2 million European attempts, including retries [Visa f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Visa%20Europe%201%20June%202018%20disruption%20-%20letter%20to%20Treasury%20Committee.md).

## Open questions

## Gaps

Independent TARGET audit results, completed measures, actual extreme-scenario recovery tests, ICBC reconnection/accurate-record milestones and Visa's private assurance results remain unavailable.

## Sources

- [Guidance on cyber resilience for financial market infrastructures](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Guidance%20on%20cyber%20resilience%20for%20financial%20market%20infrastructures%20-%202016.md) · tier 1 · standard · 2016
- [Principles for financial market infrastructures](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Principles%20for%20financial%20market%20infrastructures%20-%20recovery%20objective%202012.md) · tier 1 · standard · 2012
- [In the Matter of Industrial and Commercial Bank of China Financial Services LLC - Order Instituting Administrative and Cease-and-Desist Proceedings, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/SEC%20ICBC%20Financial%20Services%20ransomware%20records%20order%20-%20December%202024.md) · tier 1 · judgment · 2024
- [TARGET Services incident of 27th February 2025 - Post-mortem Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%2027%20February%202025%20-%20post-mortem%20report.md) · tier 1 · report · 2025
- [Letter from Visa regarding service disruption, 15 June 2018](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Visa%20Europe%201%20June%202018%20disruption%20-%20letter%20to%20Treasury%20Committee.md) · tier 1 · testimony · 2018

- [Bank of England announces supervisory action over Visa Europe’s June 2018 partial outage incident](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Bank%20of%20England%20supervisory%20action%20on%20Visa%20outage%20-%20March%202019.md) · tier 3 · webpage · 2019
- [Implementation monitoring of the PFMI: Level 3 assessment on Financial Market Infrastructures’ Cyber Resilience](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CPMI-IOSCO%20cyber%20resilience%20implementation%20assessment%20-%202022.md) · tier 2 · report · 2022
- [Operational matters - T2-Coordination Group, 26 June 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ECB%20T2%20operational%20matters%20-%2026%20June%202025.md) · tier 2 · report · 2025
- [Exclusive-ICBC puts capital into US unit, seeks cyber review after hack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICBC%20capital%20injection%20and%20unsettled%20Treasury%20trades%20-%20Reuters%20November%202023.md) · tier 3 · article · 2023
- [Letter to Markus Ferber on the TARGET Services incident of 27 February 2025 (QZ-017)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Lagarde%20to%20Ferber%20-%20TARGET%20incident%20review%20and%20external%20audit%20November%202025.md) · tier 3 · testimony · 2025
- [Operational resilience in a macroprudential framework](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Operational%20resilience%20in%20a%20macroprudential%20framework%20-%20ICBC%20clearing%20case.md) · tier 2 · report · 2024
- [Specific Direction 9 requiring Visa Europe to review and adopt appropriate incident communication strategy and response plans](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PSR%20Specific%20Direction%209%20-%20Visa%20crisis%20communications%202019.md) · tier 2 · standard · 2019
- [TARGET Services Annual Report 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TARGET%20Services%20Annual%20Report%202025%20-%20February%20outage%20follow-up.md) · tier 3 · report · 2026
- [Final Notice: R. Raphael & Sons plc](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Raphaels%20Bank%20-%20Recovery%20Assumptions%20and%20Remediation%20Assessment.md) · tier 2 · report · 2019
- [Final Notice: Royal Bank of Scotland Plc, National Westminster Bank Plc, Ulster Bank Ltd](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/RBS%20IT%20Incident%20-%20Tested%20Rollback%20and%20Functional%20Recovery.md) · tier 2 · report · 2014
