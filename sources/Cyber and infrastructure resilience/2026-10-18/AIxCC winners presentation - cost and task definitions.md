---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Announcing the Winners of DARPA's AI Cyber Challenge"
author: ["Carney, Andrew"]
publisher: "DARPA (copy hosted by Trail of Bits)"
link: "https://trailofbits.com/documents/AIxCC_Main_Stage_Presentation.pdf"
tier: 2
---

# Announcing the Winners of DARPA's AI Cyber Challenge

**Provenance.** Original organizer presentation hosted by a finalist; complete extracted deck read, especially the aggregate-results and cost slides. Title/byline from slide 1. No issue date appears in the extracted deck; it is the August 2025 winners presentation.

**Who is behind it.** Andrew Carney led AIxCC. A program-benefits presentation with original aggregate measurements, not an independent audit. The deck predates DARPA's denominator correction.

## Facts

- The cost denominator is "COST PER TASK SUCCESS", encompassing "(PoV, Patch, SARIF, or a Bundle)" (cost slide). As of the final-results presentation; original organizer definition. The approximately $152 metric is not cost per distinct vulnerability, accepted patch or installed fix. ^f1
- The final-round data slide reports $359k as "Total spent (Compute + LLM)" and $82k as "LLM Spend", alongside 1.9m model queries (Final Round Data Points). Original presentation; these are competition operating resources, with no staff-development, organizer or upstream-review cost accounting. ^f2
- The deck reports an average time to patch of "45 minutes" (aggregate synthetic results and final data slides). Original August 2025 competition statistic; the clock origin and censoring are not specified here. ^f3
- Its original synthetic results are 54 found and 43 patched out of seventy: "77% (54/70)" found; the real-bug slide separately has six C discoveries, twelve Java discoveries and eleven Java patches, including three without a PoV. As-of-presentation counts; the seventy denominator is superseded by [[DARPA AIxCC final results - corrected August 2025]]. ^f4

## Views

- Carney presents automated patch development as fast, scalable and economical. These are organizer interpretations, not demonstrated lifecycle savings. ^v1

## Summary

The deck supplies the missing definition behind the widely repeated $152 figure. A successful proof, patch, static-alert assessment and linkage bundle are different outputs; a vulnerability can generate several of them. The expense scope combines cloud compute and LLM use during the final round. It does not price engineering the system or shepherding a fix through upstream review.

## Key numbers

- About $152 per successful competition task; $359k aggregate compute plus LLM spending; $82k LLM spending.
- Do not substitute the $151/$181/$263 **per score point** figures in finalist comparisons for this task metric.

## Methods and limits

- Small single-field data slides avoid ambiguous row alignment; team-by-team tables were not used here.
- Deck retains obsolete seventy denominator and no full cost methodology; later technical reports have revised counts and slightly different aggregates.
- No claim that the supplied real-bug patches were merged.
