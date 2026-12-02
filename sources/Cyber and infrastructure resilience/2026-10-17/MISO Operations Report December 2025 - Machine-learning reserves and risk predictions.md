---
type: "source"
kind: "report"
title: "Operations Report: Markets Committee of the Board of Directors, December 9, 2025"
author: ["Midcontinent Independent System Operator"]
issued: "2025-12-09"
publisher: "MISO"
link: "https://cdn.misoenergy.org/20251209%20Markets%20Committee%20of%20the%20BOD%20Item%2006%20MISO%20Operations%20Report730265.pdf"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MISO's machine-learning operational risk platform

**Provenance.** Official board report read, especially pp.2–4 and 11. Risk chart on p.3 visually checked against the rendered PDF; extracted text alone scrambles the layout.

**Who is behind it.** Grid operator reporting to its board on its own operations. Useful disclosed adverse prediction result, but no independent validation or full model specification.

## Facts
- Dynamic short-term reserves are "set using a machine learning model" (p.4). Original operator statement as of 2025-12-09; current use includes reserve provision and decision support. ^f1
- "Automation" appears under FUTURE, not TODAY (p.4). Same date; the report does not establish independent AI dispatch or switching. ^f2
- The chart headed "RISK PREDICTION ACCURACY" shows 92% OVERALL and 0% HIGH RISK DAYS, alongside six actual high-risk days (p.3). Original results for September–November as of 2025-11-23; some November data unavailable. Values and labels visually verified. ^f3
- "No reliability actions were needed this fall" (p.11). Original operator statement; p.11 data as of 2025-11-24. The prediction result is not evidence of an AI-caused outage. ^f4

## Views
- MISO proposes hourly predictions, broader reserve products, richer inputs and more automation as platform maturity increases (p.4); benefits are prospective. ^v1

## Summary
The report establishes operational influence over reserve requirements without documenting an autonomous command path to equipment. Its overall prediction metric coexists with poor performance on the high-risk-day subset. The report does not define the risk threshold, denominator or accuracy formula sufficiently to reconstruct performance.

## Key numbers
- 92% overall; 0% high-risk-day prediction accuracy; six actual high-risk days (p.3, original labels preserved).

## Methods and limits
Board dashboard rather than model-evaluation paper. No per-action approval, override path, reserve guardrails, model lineage or cyber test.
