---
type: "source"
kind: "paper"
title: "Integrating Large Language Models into Security Incident Response"
author: ["Kramer, Diana","Rosique, Lambert","Narotam, Ajay","Bursztein, Elie","Kelley, Patrick Gage","Thomas, Kurt","Woodruff, Allison"]
issued: "2025-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/soups2025/presentation/kramer"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["AI assistance for security incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Integrating Large Language Models into Security Incident Response

**Provenance.** SOUPS 2025 paper, pp. 133–148; read primary PDF methods/results. [PDF](https://www.usenix.org/system/files/soups2025-kramer.pdf). Full text unavailable for this shared publication: permission is limited to “personal or classroom use” (p. 133).

**Who is behind it.** Google authors/employees and DataPhant's Lambert Rosique evaluate Gemini 1.5 Flash. Vendor affiliation; peer-reviewed venue.

## Facts

- 18 Google analysts; 50 closed 2022–2023 incidents; 15 participants wrote 142 summaries under five AI-draft/five-from-scratch assignments (§3, pp. 135–137). Original 2024 experiment, published 2025. ^f1
- Mean completion 250 s AI versus 310 s control, p=.208: “not statistically significant” (§4.2, p. 141). Clock includes reading unfamiliar tickets; drafting cannot be isolated (p. 142, n. 12). Original. ^f2
- Autonomous drafts attracted factual-error complaints in 89/211 comparisons and omissions in 73/211 (§4.1); “factual inaccuracies” (p. 134). Comparisons repeat 50 incidents. Original 2025 report. ^f3

## Views

- Authors favor assisted over autonomous drafting; factuality limits remain (§5). ^v1

## Summary

Controlled retrospective summary-writing evidence with a statistically inconclusive time difference; it does not time live investigation or containment.

## Key numbers

250/310 seconds; 142 drafts; 18 total analysts.

## Methods and limits

Single employer/model; limited power; retrospective familiarization; five incident categories. Human preference is not accuracy. Distinct from [[Google incident-summary and executive-update experiments 2024]].
