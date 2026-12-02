---
type: "source"
kind: "report"
title: "Tracking AI Chips: What Does It Cost?"
subtitle: "Modeling the Cost-Effectiveness of Two AI Chip Location Verification Approaches"
author: ["Feldgoise, Jacob","Miller, Kyle","Dohmen, Hanna"]
issued: "2026-09-29"
publisher: "Center for Security and Emerging Technology"
link: "https://cset.georgetown.edu/article/tracking-ai-chips-what-does-it-cost/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI chip diversion and export verification"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Tracking AI Chips: What Does It Cost?

## Provenance

CSET technical companion article, found in the Escher draft. Read the original article's model design, cost prose, results, conclusions and Appendix B; helper text 86ddad5ba4ad96e4.txt. It is a separate work from the already-held Tracking AI Chips issue brief, which explicitly left this companion unread. No model code or embedded workbook was inspected.

## Who is behind it

CSET authors evaluate their own policy model; modeled economics rather than independent operational evidence.

## Facts

- Baseline assumptions include three million covered chips, at least 114,000 diverted and twice-yearly inspections: "3 million chips" (Model Design). Original September 2026 model assumptions. ^f1
- PLV costs are "annual": approximately $2.59–72.43m rented or $3.09–28.81m owned, with five-year hardware amortization (Cost Estimates). Original September 2026 estimates. ^f2
- Inspections never outperform either PLV variant across "10.5 million scenarios"; overlapping outcome ranges tie (Results). Original September 2026 simulation, not observed enforcement. ^f3

## Views

- The authors favor PLV plus limited inspections, but warn correlated compromise hiding entire clusters could favor physical checks (Conclusions; Appendix B.9). ^v1

## Summary

The model compares ranges of expected detections per dollar across cluster, diversion and inspection scenarios. Sensitivity to independent per-chip failures does not establish robustness to a cluster-wide compromise. The separate issue brief has an existing source note.

## Key numbers

See f1–f3.

## Methods and limits

Static scenarios, not probabilities. Code, workbooks and embedded tables were not inspected; costs above come from prose.
