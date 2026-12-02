---
type: topic
title: "AML alert workloads, coverage gaps and outcome definitions"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AML alert workloads, coverage gaps and outcome definitions

**Scope.** Bank transaction-monitoring workloads, suppression/caps, threshold review, suspicious-report filing and competing definitions of a false positive. These are institutional analogies for [[AI monitor calibration and adversarial evaluation]] and [[Financial model validation and independent challenge]]; [[Cross-institution financial-crime sharing and privacy safeguards]] covers sharing rather than within-bank detection.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **A low alert-to-report conversion is not a ground-truth false-positive rate.** BPI's approximately 4% aggregate conversion mixes alert/SAR populations, while Irish guidance deliberately defines outcomes by filing disposition ([BPI f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Getting%20to%20Effectiveness%20-%20BPI%202018%20AML%20alert%20survey.md), [Central Bank f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Ireland%20credit%20institution%20REQ%202026%20-%20Alert%20outcome%20definitions.md)).

- **Suppressing alerts or limiting review can hide unresolved risk.** FCA documents large HSBC suppression/lookbacks; U.S. Bancorp admits direct caps replaced by thresholds chosen to reproduce the same review limit ([FCA f1-f5](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202021%20FCA%20decision%20-%20Suppressed%20transaction%20monitoring%20alerts.md), [U.S. Bancorp f1-f5](../sources/AI%20security%20and%20control/2026-10-19/US%20Bancorp%202018%20admitted%20facts%20-%20Alert%20caps%20and%20below-threshold%20testing.md)).

- **Missing monitoring and generated-but-unreviewed alerts are different failures.** TD admits 92% transaction-volume/74% value omissions in a specified period; FinCEN separately identifies backlogs, paused scenarios and overdue reviews ([TD f1-f5](../sources/AI%20security%20and%20control/2026-10-19/TD%20Bank%202024%20admitted%20facts%20-%20Transaction%20monitoring%20coverage.md), [FinCEN order f1-f7](../sources/AI%20security%20and%20control/2026-10-19/TD%20Bank%202024%20FinCEN%20order%20-%20Backlogs%20and%20monitoring%20gaps.md)).

- **Filing totals and vendor improvement claims retain their denominators.** FinCEN reports fiscal-year SAR filings; HSBC claims 60% fewer false-positive cases without absolute counts or a public validation protocol ([FinCEN review f1-f4](../sources/AI%20security%20and%20control/2026-10-19/FinCEN%20FY2025%20Year%20in%20Review%20-%20SAR%20filing%20counts.md), [HSBC f1-f3](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202024%20AI%20monitoring%20-%20Relative%20false-positive%20reduction.md)).

## Facts

### Administrative counts and outcome conventions

- FinCEN's FY2025 review reports about 4.82 million SARs, including 2.8 million from depository institutions. Activity categories overlap and represent suspicion rather than proved crimes; satisfaction surveys are not report precision ([FinCEN f1-f4](../sources/AI%20security%20and%20control/2026-10-19/FinCEN%20FY2025%20Year%20in%20Review%20-%20SAR%20filing%20counts.md)).
- BPI's voluntary bank survey reports approximately sixteen million AML alerts and over 633,000 SARs for seventeen 2017 respondents. Alert/SAR units and populations differ, so approximately 4% conversion cannot be subtracted from 100% to label a false-positive rate ([BPI 2018 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Getting%20to%20Effectiveness%20-%20BPI%202018%20AML%20alert%20survey.md)).
- Ireland's 2026 questionnaire calls alerts leading individually or jointly to STR filing true positives and those closed without filing false positives. Year-end unresolved alerts enter neither outcome count; this is an operational convention, not adjudicated legitimacy ([Central Bank of Ireland 2026 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Ireland%20credit%20institution%20REQ%202026%20-%20Alert%20outcome%20definitions.md)).
- HSBC reports about 980 million monthly transactions checked and 60% fewer false-positive cases after an AI partnership, piloted in 2021. The relative case reduction has no disclosed absolute denominator, interval or independent validation ([Calvery 2024 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202024%20AI%20monitoring%20-%20Relative%20false-positive%20reduction.md)).

### Suppression, review limits and blind spots

- FCA's 2021 HSBC notice says 67% of UK CAMP alerts were suppressed in 2015. An erroneous Wales rule affected 89,000 alerts; a separate selected lookback reviewed 100,000 of 4.4 million suppressed alerts. SAR yield from these reviews is not a population error rate ([FCA 2021 f1-f5](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202021%20FCA%20decision%20-%20Suppressed%20transaction%20monitoring%20alerts.md)).
- U.S. Bancorp admits a review quota falling from 1,500 monthly in 2004 to 500 by 2009, later replicated indirectly by fixed thresholds. High SAR rates in selected below-threshold tests preceded abandonment of those tests; reviewed samples are not all transactions ([U.S. Bancorp 2018 f1-f5](../sources/AI%20security%20and%20control/2026-10-19/US%20Bancorp%202018%20admitted%20facts%20-%20Alert%20caps%20and%20below-threshold%20testing.md)).
- TD's admitted facts quantify January 2018-April 12, 2024 automated-monitoring omissions as 92% of transaction count and 74% of value, over 14.6 billion transactions/$18.3 trillion. These are unmonitored flows, not proved laundering; only one of about forty scenarios had quantitative threshold testing during 2018-2022 ([DOJ and TD 2024 f1-f5](../sources/AI%20security%20and%20control/2026-10-19/TD%20Bank%202024%20admitted%20facts%20-%20Transaction%20monitoring%20coverage.md)).
- FinCEN's TD order identifies over 70,000 backlogged alerts in 2018 separately from missed generated alerts and absent scenarios, and records years-overdue mandatory reviews. Its lookback deadline no later than April 2027 is a prospective obligation, without completed remediation evidence ([FinCEN 2024 f1-f7](../sources/AI%20security%20and%20control/2026-10-19/TD%20Bank%202024%20FinCEN%20order%20-%20Backlogs%20and%20monitoring%20gaps.md)).

## Views

## Contradictions

The Irish closed-without-STR convention differs from FCA's distinction between technically false and validly generated but unproductive alerts. Filing conversion, case reduction and criminal-classification accuracy are therefore not interchangeable ([Ireland f2-f3](../sources/AI%20security%20and%20control/2026-10-19/Ireland%20credit%20institution%20REQ%202026%20-%20Alert%20outcome%20definitions.md), [FCA f5](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202021%20FCA%20decision%20-%20Suppressed%20transaction%20monitoring%20alerts.md), [BPI f3](../sources/AI%20security%20and%20control/2026-10-19/Getting%20to%20Effectiveness%20-%20BPI%202018%20AML%20alert%20survey.md)).

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No common independently labelled transaction population supports pooled sensitivity, specificity or causal staffing effects. Current TD lookback results and verified remediation remain missing; country, year and reporting conventions differ.

## Sources

- [Financial Crimes Enforcement Network (FinCEN): Year in Review for Fiscal Year 2025](../sources/AI%20security%20and%20control/2026-10-19/FinCEN%20FY2025%20Year%20in%20Review%20-%20SAR%20filing%20counts.md) · tier 1 · report
- [Decision Notice: HSBC Bank plc](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202021%20FCA%20decision%20-%20Suppressed%20transaction%20monitoring%20alerts.md) · tier 1 · report · 2021
- [United States v. TD Bank US Holding Company and TD Bank, N.A.: Statement of Facts (Attachment A)](../sources/AI%20security%20and%20control/2026-10-19/TD%20Bank%202024%20admitted%20facts%20-%20Transaction%20monitoring%20coverage.md) · tier 1 · court-filing · 2024
- [In the Matter of TD Bank, N.A. and TD Bank USA, N.A.: Consent Order Imposing Civil Money Penalty](../sources/AI%20security%20and%20control/2026-10-19/TD%20Bank%202024%20FinCEN%20order%20-%20Backlogs%20and%20monitoring%20gaps.md) · tier 1 · report · 2024
- [United States v. U.S. Bancorp: Statement of Facts (incorporated in the Deferred Prosecution Agreement)](../sources/AI%20security%20and%20control/2026-10-19/US%20Bancorp%202018%20admitted%20facts%20-%20Alert%20caps%20and%20below-threshold%20testing.md) · tier 1 · court-filing · 2018
- [Getting to Effectiveness - Report on U.S. Financial Institution Resources Devoted to BSA/AML & Sanctions Compliance](../sources/AI%20security%20and%20control/2026-10-19/Getting%20to%20Effectiveness%20-%20BPI%202018%20AML%20alert%20survey.md) · tier 2 · report · 2018
- [Harnessing the power of AI to fight financial crime](../sources/AI%20security%20and%20control/2026-10-19/HSBC%202024%20AI%20monitoring%20-%20Relative%20false-positive%20reduction.md) · tier 3 · post · 2024
- [Guidance Notes: Risk Evaluation Questionnaire - Credit Institutions (version 2.1)](../sources/AI%20security%20and%20control/2026-10-19/Ireland%20credit%20institution%20REQ%202026%20-%20Alert%20outcome%20definitions.md) · tier 2 · report · 2026
