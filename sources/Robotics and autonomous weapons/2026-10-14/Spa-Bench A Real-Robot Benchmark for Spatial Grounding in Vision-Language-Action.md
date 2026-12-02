---
type: source
kind: paper
title: "Spa-Bench: A Real-Robot Benchmark for Spatial Grounding in Vision-Language-Action Models"
author: ["Tien-Smith, Justin","Pidden, Matthew","Potamias, Rolandos Alexandros"]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12696"
arxiv: "2610.12696"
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

# Spa-Bench: A Real-Robot Benchmark for Spatial Grounding in Vision-Language-Action Models

## Provenance

Imported from the dot draft `Spa-Bench - Spatial Grounding and Justified Inaction Need Matched Controls.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read main text, PDF pages 1–9; appendices, code and videos not audited. Imperial College benchmark preprint, with authors promoting their diagnostic suite. Hardware strengthens relevance; one arm and controlled tabletop conditions constrain generalization.

## Facts

- Section IV-B reports "2,892" evaluation rollouts: three policies complete 900 each, while two weak in-distribution baselines receive partial evaluation. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Section V-B reports a "28.3-percentage-point difference" for MolmoAct2 between matched spatial and direct instructions; analogous gaps are 38.3 and 40.0 points. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Tien-Smith: Tien-Smith and coauthors interpret matched-scene gains under explicit target names as evidence against motor difficulty being the sole cause. Familiar components were retained while selected concept–argument combinations were withheld. This does not isolate a purely linguistic defect: instructions can change attention and trajectories. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered main text, PDF pages 1–9; appendices, code and videos not audited. Imperial College benchmark preprint, with authors promoting their diagnostic suite. Hardware strengthens relevance; one arm and controlled tabletop conditions constrain generalization.

Section IV-B reports 2,892 evaluation rollouts: three policies complete 900 each, while two weak in-distribution baselines receive partial evaluation.

Section V-B reports a 28.3-percentage-point difference for MolmoAct2 between matched spatial and direct instructions; analogous gaps are 38.3 and 40.0 points.

Authors interpret matched-scene gains under explicit target names as evidence against motor difficulty being the sole cause. Familiar components were retained while selected concept–argument combinations were withheld. This does not isolate a purely linguistic defect: instructions can change attention and trajectories.

No-intervention conditions are zero-shot; remaining stationary is not sufficient evidence of correct judgment. Cross-task-object comparisons are descriptive, resets approximate, and model adaptation differs.

evaluate required action and justified inaction jointly, with matched controls, rather than rewarding inactivity or aggregate task success alone.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- Section IV-B reports "2,892" evaluation rollouts: three policies complete 900 each, while two weak in-distribution baselines receive partial evaluation. (Facts ^f1)

- Section V-B reports a "28.3-percentage-point difference" for MolmoAct2 between matched spatial and direct instructions; analogous gaps are 38.3 and 40.0 points. (Facts ^f2)

## Methods and limits

No-intervention conditions are zero-shot; remaining stationary is not sufficient evidence of correct judgment. Cross-task-object comparisons are descriptive, resets approximate, and model adaptation differs.

Analyst: evaluate required action and justified inaction jointly, with matched controls, rather than rewarding inactivity or aggregate task success alone.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/pdf/2610.12696). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

