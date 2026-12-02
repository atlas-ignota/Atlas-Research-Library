---
type: "source"
kind: "paper"
title: "Randomized Controlled Trials for Microsoft Copilot for Security"
author: ["Edelman, Benjamin G.","Bono, James","Peng, Sida","Rodriguez, Roberto","Ho, Sandra"]
issued: 2023
publisher: "Elsevier BV"
link: "http://dx.doi.org/10.2139/ssrn.4648700"
doi: "10.2139/ssrn.4648700"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["AI assistance for security incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Randomized Controlled Trials for Microsoft Copilot for Security

**Provenance.** Microsoft experiment; read January 2024 whitepaper, pp. 2–15, 19; tables pp. 4, 7, 10, 12 visually checked. SSRN helper matches this expanded work. [Inspected edition](https://www.microsoft.com/content/dam/microsoft/final/en-us/microsoft-product-and-services/microsoft-dynamics-365/pdf/Microsoft-Copilot-for-Security-productivity-findings-Whitepaper-Jan2024.pdf); [rebranded edition](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/microsoft_security_copilot_economic_report_v4_accessible.pdf). Full text unavailable: “no part of this document may be reproduced” (p. 19).

**Who is behind it.** Microsoft evaluates its own product; external recruits.

## Facts

- October 2023: “149 novices”; December 2023–January 2024: 147 professionals, randomized within cohorts; simulated ransomware/BEC tasks (pp. 2–4, 9). Original. ^f1
- Time savings, “Holding accuracy/quality constant” (pp. 7, 12): regression-predicted comparison, not raw minutes. Original January 2024 results: ^f2

| Task | Novices | Professionals |
|---|---:|---:|
| Overall |25.9%|23.1%|
| Script analysis |22.0%|10.1%|
| Incident report |16.7%|20.5%|
| Incident summary |28.5%|46.2%|
| Guided response |19.2%|−26.3%|

- Accuracy: 35% relative improvement for novices, 7% professionals; professional score 9.74 versus 9.07/15 (pp. 4, 9–10). “7% more accurate”; essay grading omitted hallucination checks (p. 5). Original January 2024. ^f3
- [November 2023 WorkLab account](https://www.microsoft.com/en-us/worklab/work-trend-index/copilots-earliest-users-teach-us-about-generative-ai-at-work), Security, repeats 44% accuracy gain; January 2024 p. 9 footnote 3 revises cleaning/grading. Different editions, same cohort. ^f4

- In novices, raw controls finished “5 minutes slower”; users estimated 38 minutes saved (p. 14). January 2024 original; perceived savings are a separate measure. ^f5

## Views

- Authors suggest loading delays explain professionals' slower response task (p. 7). ^v1

## Summary

Controlled assistance evidence; four tasks differ substantially.

## Key numbers

See task table.

## Methods and limits

Below-chance scorers excluded; professionals lacked customary tools. P. 6 advertises 22% speed versus p. 7's 23.1%; preserve discrepancy. Novice summary p=.07, response p=.11; professional script p=.15; other tabulated speed comparisons p<.05. No verified containment clock.
