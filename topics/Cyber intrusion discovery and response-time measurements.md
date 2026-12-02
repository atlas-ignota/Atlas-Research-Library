---
type: topic
title: "Cyber intrusion discovery and response-time measurements"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cyber intrusion discovery and response-time measurements

**Scope.** Ordinary cyber compromise-to-discovery and alert-to-action/containment measurements, selected samples and metric validity. [[Detection to verified stop in AI agent incidents]] retains the AI-agent response chain; [[Abuse reporting and provider response]] covers external notices.

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **Verizon's 2025 DBIR excludes actor-disclosed cases from its n=204 discovery-method chart: infrastructure monitoring accounts for 18%, employee reports 14% and log review 8%. These conditional shares are not representative victim-first-discovery rates.** [2025 Data Breach Investigations Report f2](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%202025%20DBIR%20-%20Discovery%20Methods%20and%20Selection%20Bias.md)

- **Nash's 2022 VOID report analyzes 7,696 incidents from ten companies for severity-duration association and finds any significant associations consistently weak; this is not a validated universal MTTR severity proxy.** [2022 VOID Report: Get Ahead of the Incident Curve f3](../sources/AI%20security%20and%20control/2026-10-17/2022%20VOID%20Report%20-%20Get%20Ahead%20of%20the%20Incident%20Curve.md)

- **Orenbach and colleagues' sampled BlueGuard record reports 100 isolation trials averaging 27.7 ms (12.19–83.04), derived from packet RTT sums and excluding initialization; the clock measures network action rather than eradication.** [Orenbach 2025 c2i1209-11-f1](../sources/AI%20infrastructure%20security/2026-10-15/BlueGuard%20-%20DPU%20Monitoring%20and%20Measured%20Network%20Isolation.md)

## Facts

### Ordinary cyber-response measurements

These comparators show why the endpoint, timed subset and unresolved cases must accompany a number. They do not fill in missing AI incident clocks.

| Source and design | Number and measured endpoint | Limit |
|---|---|---|
| Expel vendor report | Q2 2022 manual/automated remediation-action medians 120/15 minutes; a separately described, undated queue→host-containment case 5.5 minutes. | 3,378 is the manual-action count; automated denominator is not supplied here. One action or isolated host is not eradication. [Expel f1–f2](../sources/AI%20infrastructure%20security/2026-10-12/Automated%20remediation%20-%20Benefits%20and%20customization%20for%20security%20operations.md) |
| Research SOC case reconstruction | 03:44 alert → 07:11 host network isolation: 207 minutes, derived. | One case, not a distribution or process-termination check. The same paper's 28-case mean of 53.2 days and maximum 253 days measure investigation. [SOC f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/True%20Attacks%2C%20Attack%20Attempts%2C%20or%20Benign%20Triggers%20-%20SOC%20Measurement.md) |
| Trustwave's 2014 investigations | Detection→containment median seven days, range −34 to 174 days. Endpoint: consumer records no longer exposed. | Overall 574 locations is not the timed-subset denominator. Negative values include exposure ending before discovery; censoring and tails are not recoverable. [Trustwave f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/2015%20Trustwave%20Global%20Security%20Report.md) |
| SEC analysis of Washington FY2022 reports | Mean 7.6 days from discovery until consumer-data exposure contained. | No stated timing denominator or tail. A nearby 121-record-pair count concerns notification, not this timing sample. [SEC f1–f2](../sources/AI%20infrastructure%20security/2026-10-13/Regulation%20S-P%20-%20SEC%20analysis%20of%20breach%20containment%20times%20(2024).md) |
| Randomized malware notices | 161 sites; detailed-notice arm n=53. At day 16, 62% visibly clean, leaving a derived 38% unresolved. Checks at days 1/2/4/8/16. | Visible symptoms and interval-censored observation; successful cleanup times alone omit unresolved cases. No GPU workload endpoint. [Notice experiment f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/Do%20Malware%20Reports%20Expedite%20Cleanup%20-%20An%20Experimental%20Study.md) |
| Cybersecurity Insiders / Check Point survey | 23% report remediation taking over a month; 62% over 24h; 8% unsure. Overall n=937 respondents. | Timing-item denominator unspecified, restoration-oriented self-report. This is not a Unit 42 measured containment study. [Cloud survey f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/2025%20Cloud%20Security%20Report%20-%20Check%20Point%20and%20Cybersecurity%20Insiders.md) |
| SANS 2023 response survey | Respondents estimated their organization's average detection→containment; authors describe 76% of incidents within 24h. | The headline is not an independently counted incident percentile. Timing denominator and histogram were not verified in the retained reading. [SANS f1–f2](../sources/AI%20infrastructure%20security/2026-10-13/SANS%202023%20Incident%20Response%20survey.md) |
| Mandiant M-Trends 2026, selected 2025 investigations | Median dwell 14 days; BRICKSTORM average dwell 393 days. | Compromise→discovery, not post-alert response. External-notification median is 25 days in prose versus 26 in a figure. [M-Trends f1, f3–f5](../sources/AI%20infrastructure%20security/2026-10-13/M-Trends%202026%20-%20Executive%20Edition.md) |

- Orenbach and colleagues' sampled BlueGuard record reports 100 isolation trials averaging 27.7 ms (12.19–83.04), derived from packet RTT sums and excluding initialization; the clock measures network action rather than eradication. [Orenbach 2025 c2i1209-11-f1](../sources/AI%20infrastructure%20security/2026-10-15/BlueGuard%20-%20DPU%20Monitoring%20and%20Measured%20Network%20Isolation.md)

- Zhang and colleagues' sampled CloudRadar record gives about 5.11 ms from sensitive victim operations to alarm with five-point 1-ms windows; this does not measure response completion or hidden-AI-workload discovery. [Zhang 2016 c2i1209-16-f1](../sources/AI%20infrastructure%20security/2026-10-15/CloudRadar%20-%20Alarm%20Latency%20and%20Detection%20Capacity%20Boundaries.md)

- Verizon's 2025 DBIR excludes actor-disclosed cases from its n=204 discovery-method chart: infrastructure monitoring accounts for 18%, employee reports 14% and log review 8%. These conditional shares are not representative victim-first-discovery rates. [2025 Data Breach Investigations Report f2](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%202025%20DBIR%20-%20Discovery%20Methods%20and%20Selection%20Bias.md)

- Nash's 2022 VOID report analyzes 7,696 incidents from ten companies for severity-duration association and finds any significant associations consistently weak; this is not a validated universal MTTR severity proxy. [2022 VOID Report: Get Ahead of the Incident Curve f3](../sources/AI%20security%20and%20control/2026-10-17/2022%20VOID%20Report%20-%20Get%20Ahead%20of%20the%20Incident%20Curve.md)

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

Discovery-method selection and skewed durations limit comparisons. These ordinary cyber measurements are not AI-agent detection, complete containment or eradication guarantees.

## Sources

- [2022 VOID Report: Get Ahead of the Incident Curve](../sources/AI%20security%20and%20control/2026-10-17/2022%20VOID%20Report%20-%20Get%20Ahead%20of%20the%20Incident%20Curve.md) · tier 1 · report · 2022
- [Automated remediation: Benefits and customization for security operations](../sources/AI%20infrastructure%20security/2026-10-12/Automated%20remediation%20-%20Benefits%20and%20customization%20for%20security%20operations.md) · tier 1 · post · 2024
- [M-Trends 2026](../sources/AI%20infrastructure%20security/2026-10-13/M-Trends%202026%20-%20Executive%20Edition.md) · tier 1 · report · 2026
- [True Attacks, Attack Attempts, or Benign Triggers? An Empirical Measurement of Network Alerts in a Security Operations Center](../sources/AI%20infrastructure%20security/2026-10-13/True%20Attacks%2C%20Attack%20Attempts%2C%20or%20Benign%20Triggers%20-%20SOC%20Measurement.md) · tier 1 · paper · 2024
- [2015 Trustwave Global Security Report](../sources/AI%20infrastructure%20security/2026-10-13/2015%20Trustwave%20Global%20Security%20Report.md) · tier 2 · report · 2015
- [2025 Cloud Security Report](../sources/AI%20infrastructure%20security/2026-10-13/2025%20Cloud%20Security%20Report%20-%20Check%20Point%20and%20Cybersecurity%20Insiders.md) · tier 2 · report · 2025
- [2025 Data Breach Investigations Report](../sources/AI%20infrastructure%20security/2026-10-17/Verizon%202025%20DBIR%20-%20Discovery%20Methods%20and%20Selection%20Bias.md) · tier 2 · report · 2025
- [BlueGuard: Accelerated Host and Guest Introspection Using DPUs](../sources/AI%20infrastructure%20security/2026-10-15/BlueGuard%20-%20DPU%20Monitoring%20and%20Measured%20Network%20Isolation.md) · tier 2 · "paper" · 2025
- [CloudRadar: A Real-Time Side-Channel Attack Detection System in Clouds](../sources/AI%20infrastructure%20security/2026-10-15/CloudRadar%20-%20Alarm%20Latency%20and%20Detection%20Capacity%20Boundaries.md) · tier 2 · "paper" · 2016
- [Do Malware Reports Expedite Cleanup? An Experimental Study](../sources/AI%20infrastructure%20security/2026-10-13/Do%20Malware%20Reports%20Expedite%20Cleanup%20-%20An%20Experimental%20Study.md) · tier 2 · paper · 2012
- [Regulation S-P: Privacy of Consumer Financial Information and Safeguarding Customer Information](../sources/AI%20infrastructure%20security/2026-10-13/Regulation%20S-P%20-%20SEC%20analysis%20of%20breach%20containment%20times%20(2024).md) · tier 2 · legislation · 2024
- [SANS 2023 Incident Response](../sources/AI%20infrastructure%20security/2026-10-13/SANS%202023%20Incident%20Response%20survey.md) · tier 2 · report · 2023
