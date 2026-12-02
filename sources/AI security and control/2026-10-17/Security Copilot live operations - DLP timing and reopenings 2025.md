---
type: "source"
kind: "paper"
title: "Generative AI in Live Operations: Evidence of Productivity Gains in Cybersecurity and Endpoint Management"
author: ["Bono, James","Grana, Justin","Karakolios, Kleanthis","Ramakrishna, Pruthvi Hanumanthapura","Srivastava, Ankit"]
issued: "2025-04-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.08805"
arxiv: "2504.08805"
accessed: "2026-10-17"
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["AI assistance for security incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Generative AI in Live Operations: Evidence of Productivity Gains in Cybersecurity and Endpoint Management

**Provenance.** Primary Microsoft extension of [[Security Copilot live SOC productivity - Bono Grana Xu 2024]], found through the March 2025 productivity report citation. Read all twelve pages of arXiv v1. Manuscript dated March 2025, deposited April 9. [Vendor edition](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Copilot_productivity_external_Spring2025_042125_v3_remediated.pdf) is titled Security Copilot: Evidence of Productivity Gains in Live Operations; related marketing cites a Productivity Story title. One work, no duplicate. Security Copilot live operations - DLP timing and reopenings 2025 - Full text.

**Who is behind it.** Five Microsoft-affiliated authors evaluate Microsoft's product using its telemetry. Commercial self-evaluation; no external replication or independent adjudication described. License is the arXiv page's CC BY-NC-ND 4.0; format-only full-text conversion preserves the text.

## Facts

- Defender XDR cohort: 378 adopters with≥30 closed incidents both before/after adoption, matched to non-adopters; August 18 2024–February 18 2025 (§2.1, p. 4). It removes incidents with>1,000 alerts and organizations with reopening rates>.8: “approximately 12% of the data set”. These are original live records, as analyzed March 2025. ^f1
- At month 3-or-later, the paper estimates 22.88% fewer alerts per incident and 68.44% lower predicted incident reopening probability (§2.2, p. 5). Its accuracy interpretation relies on a proxy: “the initial incident resolution was incorrect” (§1.3, p. 4), rather than independent truth labels. Original March 2025 estimates. ^f2
- DLP sample: 71 organizations, 262,718 alerts, September 13 2024–March 13 2025; only alerts classified within 60 minutes. The clock runs from “the time an alert is first raised to the time it is classified” (§3.1.1, p. 7), and includes queue delay. First compliance-alert summarization defines adoption; privacy prevents distinguishing DLP from insider-risk summaries. Original March 2025 analysis. ^f3
- For true-positive DLP alerts classified via the web portal, estimated classification-time reduction is 18.38%, p=.0267 (§3.2, pp. 7–8). There is no significant reduction for false positives or API-classified alerts. This is a subset result, not all alerts 18.38% faster. Original March 2025 result. ^f4
- Separately, device-policy-conflict resolution falls 54.34%; 494 organizations and 207,804 conflicts, selected within 5 minutes–2 days (§4.1–4.2, p. 9). These are Intune configuration conflicts, not cyberattack investigations. Original March 2025 comparison. ^f5

## Views

- Authors suggest fewer alerts per incident means earlier resolution in an attack chain and fewer reopenings means better initial decisions (§1.3/§5). These are interpretations. Their suggested explanation for the missing false-positive DLP effect is explicitly conjectural (§5, p. 10). ^v1

## Summary

This study adds a direct operational triage clock and a quality proxy to Microsoft's earlier MTTR study. DLP timing is measured from alert creation, unlike the earlier study's first analyst opening. Portal/API and true/false-positive strata matter: the material benefit is confined to human-facing true positives. Reopening and alert-count results do not themselves measure minutes, containment, recall or correctness. The reported adoption event is organizational, so individual case use is not established.

## Key numbers

- DLP: 71 organizations/262,718 alerts; 18.38% reduction in the true-positive portal subset (§3).
- XDR: 378 adopters; 22.88% fewer alerts and 68.44% lower modeled reopening probability (§2).

## Methods and limits

Observational matching/fixed-effects models retain adoption selection and co-intervention confounding (§5.1). Reopening findings are sensitive: removing the high-reopening filter reduces the estimate to 18.90%, p=.137 (§2.3, p. 6). Many sensitivity specifications lose conventional significance. No independent accuracy ground truth or false-negative measurement supports equating reopening changes with correctness. DLP inclusion omits classifications exceeding 60 minutes.
