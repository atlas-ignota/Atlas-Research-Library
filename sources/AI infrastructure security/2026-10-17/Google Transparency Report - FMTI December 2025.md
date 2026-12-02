---
type: source
kind: webpage
title: "Google Transparency Report"
author: ["Foundation Model Transparency Index"]
issued: 2025
publisher: "Stanford Center for Research on Foundation Models"
link: "https://crfm.stanford.edu/fmti/December-2025/company-reports/Google_FinalReport_FMTI2025.html"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google Transparency Report

**Provenance.** December 2025 FMTI Google company assessment, read closely at indicators81,95 and96. [Edition index](https://crfm.stanford.edu/fmti/December-2025/index.html) supplies study context. This note concerns the published assessment artifact, not an unread research-paper edition; exact child-page issuance date is not shown.

**Who is behind it.** Academic FMTI research team; the edition index names Alexander Wan, Kevin Klyman, Sayash Kapoor, Nestor Maslej, Shayne Longpre, Betty Xiong, Percy Liang and Rishi Bommasani. Company-submitted disclosures and researchers' scoring justifications are explicitly separate voices. The exercise assesses transparency rather than operational security performance.

## Facts

- Indicator 95, AUP enforcement process, receives 1; indicator 96, AUP enforcement frequency, receives 0 (respective headings). As of December 2025; original researchers' disclosure scores, not detection accuracy or ban success. Source wording: “AUP enforcement frequency (Score: 0)” ^f1
- The explanation for96 says “Annual transparency reports do not include enforcement details on gemini” and that government takedown requests do not satisfy the indicator (Score justification). As of December 2025; original independent assessment of the supplied public disclosure. ^f2
- Google's disclosure under 95 describes classifiers, suspicious-prompt logging and employee review before service suspension/termination. As of December 2025; company self-description reproduced in the assessment, not independent observations that these steps occurred in any named misuse case. Source wording: “Google uses automated safety classifiers” ^f3

## Views

- The researchers judge described process sufficient for process transparency while enforcement-statistic disclosure remains insufficient. This distinguishes a documented power/workflow from evidence about how often it is exercised. ^v1

## Summary

This assessment independently corroborates a narrow gap left by the GTIG narrative reports: describing automated and human abuse handling can satisfy a process-disclosure criterion while not supplying meaningful model-service enforcement statistics. It does not establish that Google never collects those statistics or fails operationally. Indicator 81 also gives no credit for the misuse-reporting protocol, under criteria concerning acknowledgment timing and results disclosure.

For cross-provider comparisons, the separation of company statements from investigator judgment is useful. A company's general classifier description cannot be imported into a case report as proof of that case's initial discovery mechanism. Likewise a zero transparency score does not imply zero enforcement.

## Key numbers

- Process1, frequency0; binary disclosure scores, not rates (f1).

## Methods and limits

Public/company-submitted disclosure evaluation. This pass checked only the relevant criteria and did not independently audit Google's underlying operational records or all100 indicators. No stop-latency or recurrence data are added.
