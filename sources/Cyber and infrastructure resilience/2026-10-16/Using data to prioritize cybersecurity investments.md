---
type: "source"
kind: "report"
title: "Using data to prioritize cybersecurity investments"
author: ["Marsh McLennan"]
issued: "2023"
publisher: "Marsh McLennan"
link: "https://www.guycarp.com/content/dam/guycarp-rebrand/pdf/Insights/2023/Using_data_to_prioritize_cybersecurity_investments_report.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Using data to prioritize cybersecurity investments

**Provenance.** Read the complete 18-page original PDF hosted by Guy Carpenter, found through the named Marsh study and citation searches. Figures 1–2 were checked against rendered pages 9–10, because ordinary and layout extraction displaced the values. No DOI or arXiv ID is displayed. The report's closing notice says it “may not be sold, reproduced or redistributed” without prior written permission; no full text is made.

**Who is behind it.** Marsh McLennan is an insurance/reinsurance brokerage and consulting group. The source has direct access to client claims and underwriting questionnaires, but also markets its cyber advisory services and forthcoming Cyber Attritional Loss Model. It is not an independent audit of controls or a randomized study.

## Facts

- The outcome joins US claims and “notices of circumstances” (p. 6), including events without insured loss. Controls are organizational CSA self-reports, paired with November 2020–November 2021 events (p. 7). The exact number of matched firms, events and observations per control is not disclosed in the report. Original analysis, as published 2023. ^f1
- Figure 1's “Signal strength” (p. 9) is P(event | no control) / P(event | control). The table below transcribes its rows; all use the same period and undisclosed matched sample. Original unadjusted frequency associations, not severity effects or observed savings from an intervention. ^f2

| Self-reported practice | Ratio: no / yes | Implied lower event probability with control* |
| --- | ---: | ---: |
| Configuration tools enforce and redeploy baseline settings | 5.58 | 82.1% |
| Endpoint privilege management for desktop/local administrators | 2.92 | 65.8% |
| Advanced endpoint security | 2.23 | 55.2% |
| SOC/MSSP with alert thresholds and SIEM monitoring | 2.19 | 54.3% |
| Target to patch CVSS 7.0–8.9 vulnerabilities within seven days | 2.19 | 54.3% |
| Internal phishing campaign at least annually | 1.76 | 43.2% |
| Network intrusion detection/prevention | 1.67 | 40.1% |
| Target to patch CVSS 9.0–10.0 vulnerabilities within seven days | 1.57 | 36.3% |
| Sandbox email attachments before delivery | 1.56 | 35.9% |
| Additional SOC capabilities including 24-hour operation and response | 1.56 | 35.9% |

*Analyst arithmetic, 1 − 1/ratio, rounded; a re-expression of the association, not an adjusted causal estimate. The patch question measures a **target**, not verified installation time. Advanced endpoint security was the questionnaire's older tool category; the report cautions that later MDR/XDR superseded it.

- Figure 2's “Group signal strength” is 1.44 for all three MFA answers being yes (p. 10), corresponding arithmetically to 30.6% lower event probability. Individual remote-login, administrative-access and critical-data MFA ratios are 1.25, 0.85 and 0.84. These are not account-level attack-block rates. Original 2023 analysis. ^f3
- “Each control was considered in isolation” (p. 7); controls covary, so ratios cannot be multiplied or added. No multivariable adjustment, matching, uncertainty intervals, independent verification of answers, or correction for underwriting selection is disclosed. Original methods, as of 2023. ^f4

## Views

- Marsh judges automated baseline hardening the first investment priority and interprets grouped MFA as evidence for broad deployment. Its reasoning is the ranking above; it does not supply a causal identification strategy or quantify confidence intervals. ^v1

## Summary
This is directly matched control-to-outcome evidence, but its unit is a questionnaire-answer group within Marsh's clientele. It estimates separate conditional frequency ratios for reported practices, after turning some ordinal responses into binary answers. Open-ended questions were excluded. A positive CSA answer may identify a generally better administered organization, alongside the named practice. An exposed or high-threat firm may also adopt more controls after an event. The publication does not establish the timing of every questionnaire relative to the event, or handle those mechanisms statistically.

The strongest reported association is automated configuration enforcement, followed by local privilege management. Two patch targets and several detection controls are associated with lower event reporting frequency. For MFA, individual questions have weaker or reversed associations, while answering yes to all three has a modest favorable association. The endpoint combines paid claims and notices without loss: it therefore cannot be described as a measured reduction in attack success, insured cost, or total societal loss. Backups were excluded from this frequency-focused analysis, rather than shown ineffective.

## Key numbers

- November 2020–November 2021; matched sample N undisclosed (pp. 6–7).
- Unadjusted ratios 5.58 for automated hardening, 2.19 for seven-day high-severity patch target, and 1.44 for combined MFA (Figures 1–2, visually checked).
- Overall industry event rate 9.6% is a pooled portfolio rate (p. 16); control-specific absolute rates are not supplied.

## Methods and limits
Self-reported controls, self-selected insured/broker clientele, heterogeneous firms and correlated practices. No causal correction or confidence intervals; no financial severity analysis. No utility/OT-specific control-effect estimate. A report with claims dating back to 2010 is **not** a 2010–2023 matched effect study: the actual matching window is one year.
