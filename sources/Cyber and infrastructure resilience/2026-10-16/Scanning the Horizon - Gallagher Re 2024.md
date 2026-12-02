---
type: "source"
kind: "report"
title: "Scanning the Horizon: How broadening our use of cybersecurity data can help insurers"
author: ["Pocock, Ed","Poynter, James"]
issued: "2024-10-22"
publisher: "Gallagher Re"
link: "https://www.ajg.com/gallagherre/-/media/files/gallagher/gallagherre/news-and-insights/2024/october/gallagherre-cyber-scanning-the-horizon-bitsight-report.pdf"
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

# Scanning the Horizon: How broadening our use of cybersecurity data can help insurers

**Provenance.** Read the original 20-page report, found by following control-effectiveness review citations and searching scanned exposure/claims studies. Publication date and authors checked on the [publisher landing page](https://www.ajg.com/gallagherre/news-and-insights/how-broadening-our-use-of-cybersecurity-data-can-help-insurers/). The closing notice prohibits reproduction, including storage in a retrieval system, without written permission: “No part of this document may be reproduced” (closing page). No full text is made.

**Who is behind it.** Gallagher Re is a reinsurance broker; Pocock leads cybersecurity and Poynter data science. Bitsight supplied scanning data but did not receive Gallagher's claims data. Gallagher conducted the analysis and promotes its TIDE portfolio tools; Bitsight sells the measured ratings. Independence of the claims analysis does not remove those commercial interests.

## Facts

- The sample includes over 62,000 firms in 67 countries, 589 million IP addresses and “over one thousand material claims” (p. 6). The claim-size inclusion threshold and complete claims observation dates are not disclosed. Analysis conducted early 2024; p. 9 identifies scanning data as of September 2023. Original study, 2024. ^f1
- Using scans alone, the worst-scoring fifth was “3.17x” as likely to claim as the best fifth; adding industry, revenue, insurance limit and geography increased that contrast to 6.93 (p. 8). These are **risk-group** ratios, not effect estimates for one control. On previously unseen data, excluding the worst fifth would reduce portfolio loss ratio by 16.35% in the study's calculation. Original model result, 2024. ^f2
- The most useful traditional scan feature was “Patching Cadence Score (12-month low)” (p. 9); IPv4 count was the strongest technographic predictor when footprint was added, second overall to revenue (pp. 11–12). No standalone per-day patching frequency/severity coefficient is published. Original ranking, 2024. ^f3
- The appendix distinguishes “Correlation vs. causation” (p. 19) and warns that correlated risk factors can share importance, scanning vendors disagree, claims classifications are imperfect, and low event counts can conceal or manufacture patterns. Original methods disclosure, 2024. ^f4

## Views

- Gallagher argues that scan data can improve underwriting and help identify weak risks. It also suggests a visible email-security gateway may signal misconfiguration rather than failure caused by the gateway; this is a proposed explanation, not established mechanism (pp. 15–16). ^v1

## Summary
The report is a multivariable predictive improvement on separate one-control correlations. Gradient-boosted models combine firm characteristics with externally measured technology indicators, test incremental predictive information and assess performance on unseen data. Bootstrap resampling expresses uncertainty in model-ranking performance. It finds patch behavior useful and adds a major exposure measure, IP count, which is imperfectly correlated with firm revenue.

The headline loss-ratio improvement comes from removing selected customers, not from installing a control in those customers. It is therefore evidence for risk selection using scans, not an observed 16.35% reduction in customer losses caused by hardening. Feature importance also does not measure the consequence of changing a feature: IP footprint captures activity and exposure; other features may capture organizational maturity or portfolio composition. Scores for retained best and merely good risks are difficult to distinguish.

## Key numbers

- >62,000 companies; >1,000 above-threshold claims; 67 countries (p. 6).
- Worst/best fifth claim-frequency ratios: 3.17 scans only; 6.93 scans plus firm data (p. 8).
- Hypothetical exclusion reduces portfolio loss ratio 16.35% (p. 8), **not** control treatment efficacy.

## Methods and limits
External scans rather than control self-reports. Multivariable prediction, unseen-data evaluation and bootstrapping address prediction error and some observable differences; they do not identify causal effects, remove purchase/underwriting selection or establish comparable insured terms. Exact temporal alignment, materiality threshold, matching rate and sector-specific samples are incomplete. No utility/OT-specific incident-loss result.
