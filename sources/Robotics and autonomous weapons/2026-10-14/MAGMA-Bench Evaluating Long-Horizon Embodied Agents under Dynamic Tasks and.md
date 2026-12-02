---
type: source
kind: paper
title: "MAGMA-Bench: Evaluating Long-Horizon Embodied Agents under Dynamic Tasks and Execution Failures"
author: ["Bernat, Loan","Grard, Matthieu","Herbulot, Ariane","Lamiraux, Florent"]
issued: 2026-10-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.13534"
arxiv: "2610.13534"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# MAGMA-Bench: Evaluating Long-Horizon Embodied Agents under Dynamic Tasks and Execution Failures

## Provenance

Imported from the dot draft `MAGMA-Bench - Persistent Coordination and Conditional Robustness Need Distinct Measures.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read main text, pages 1–8; supplementary material and code not audited. Siléane/LAAS-CNRS benchmark preprint under review. Authors advocate their task-level evaluation; simulated skills do not establish end-to-end robot reliability.

## Facts

- Section 4.3 reports "1,254 episodes" derived from 99 nominal tasks, perturbations and three semantic realizations; frontier comparisons use 215 episodes with one realization. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Section 5.1 says generated state summaries "underperform" the full-history baseline; oracle task-state descriptions improve performance. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Bernat: Bernat and coauthors infer that maintaining assignments and suspended commitments is challenging. Single/multi-robot scenario populations differ, so their comparison does not isolate a causal effect of adding robots. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered main text, pages 1–8; supplementary material and code not audited. Siléane/LAAS-CNRS benchmark preprint under review. Authors advocate their task-level evaluation; simulated skills do not establish end-to-end robot reliability.

Section 4.3 reports 1,254 episodes derived from 99 nominal tasks, perturbations and three semantic realizations; frontier comparisons use 215 episodes with one realization.

Section 5.1 says generated state summaries underperform the full-history baseline; oracle task-state descriptions improve performance.

Authors infer that maintaining assignments and suspended commitments is challenging. Single/multi-robot scenario populations differ, so their comparison does not isolate a causal effect of adding robots.

Conditional robustness uses each model's own clean-success subset; higher retention does not imply higher absolute success. Scheduled faults are fixed; realized exposure depends on reaching the relevant stage. Open-ended answers use a model judge; terminal labels are not root causes.

structured memory helps only when accurate; evaluate resumption and changed instructions explicitly; avoid extrapolating skill-level results to perception or real-time control.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- Section 4.3 reports "1,254 episodes" derived from 99 nominal tasks, perturbations and three semantic realizations; frontier comparisons use 215 episodes with one realization. (Facts ^f1)

- Section 5.1 says generated state summaries "underperform" the full-history baseline; oracle task-state descriptions improve performance. (Facts ^f2)

## Methods and limits

Conditional robustness uses each model's own clean-success subset; higher retention does not imply higher absolute success. Scheduled faults are fixed; realized exposure depends on reaching the relevant stage. Open-ended answers use a model judge; terminal labels are not root causes.

Analyst: structured memory helps only when accurate; evaluate resumption and changed instructions explicitly; avoid extrapolating skill-level results to perception or real-time control.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/pdf/2610.13534). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

