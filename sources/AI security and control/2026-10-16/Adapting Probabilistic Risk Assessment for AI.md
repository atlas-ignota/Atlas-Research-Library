---
type: "source"
kind: "paper"
title: "Adapting Probabilistic Risk Assessment for AI"
author: ["Wisakanto, Anna Katariina", "Rogero, Joe", "Casheekar, Avyay M.", "Mallah, Richard"]
issued: "2025-04-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.18536"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Validation of quantitative risk assessments"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2504.18536"
license: "https://creativecommons.org/licenses/by/4.0/"
---

# Adapting Probabilistic Risk Assessment for AI

## Provenance
Read arXiv v 3 (2025-07-02), especially §§1–3 and 5.3–5.4, found by searching AI applications of engineering PRA. DOI/arXiv helper verified first-release metadata. The [arXiv version history](https://arxiv.org/abs/2504.18536) identifies this later edition and its CC BY 4.0 license.

Adapting Probabilistic Risk Assessment for AI - Full text

## Who is behind it
All four authors are affiliated with the Center for AI Risk Management & Alignment. They advocate their own PRA framework/workbook; this is a proposed method rather than an independent evaluation of its predictive performance.

## Facts
- The framework decomposes hazard pathways and records evidence, assumptions and severity/likelihood bands (§§3–4). Its likelihood scale concerns occurrence "during the assessment time frame" (p. 24), so comparisons require the assessor's actual time window. As of July 2025; original proposal. ^f1
- The limitations say "making rigorous validation difficult" (§5.3, p. 36) for novel risks. Future research calls for hindcasting and "tracking accuracy against observable indicators" (§5.4, p. 37). These are proposed validation routes, not completed calibration results. ^f2

## Views
- Wisakanto and coauthors argue that documented order-of-magnitude reasoning improves auditability and decision support even when probabilities are imprecise (§5.3). They acknowledge unknown unknowns, shared knowledge gaps, scarce experts and incentive dependence. No measured catastrophic-risk calibration gain is supplied. ^v1

## Summary
PRA for AI adapts event/fault trees, a hazard taxonomy, uncertainty tracing and assessment rubrics to AI systems whose behavior and deployment contexts change. It emphasizes integrating measurements with reasoned projections instead of treating benchmark pass/fail results as societal risk. The source is useful because it explicitly recognizes the gap between defensible elicitation and validated absolute risk. Future validation, larger case studies and modeling correlated failure modes remain research tasks. The paper does not empirically compare WASH-1400, Shuttle or FAA forecasts against accidents.

## Key numbers
- No resolved-event calibration dataset or observed catastrophic-failure exposure is reported in the sections read.

## Methods and limits
Framework and workbook proposal, with illustrative scales; review targeted the uncertainty/validation claims, not every appendix. Keep the original first-release date separate from the July 2 version read.
