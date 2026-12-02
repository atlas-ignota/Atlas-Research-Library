---
type: "source"
kind: "paper"
title: "Agent Evaluation Reliability: More Tasks Won't (Always) Fix An Agent Leaderboard"
author: ["Hardy, Michael", "Azam, Ruhana", "Reuel, Anka", "Kochenderfer, Mykel", "Koyejo, Sanmi"]
issued: 2026-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.00651"
doi: "10.48550/arXiv.2610.00651"
arxiv: "2610.00651"
license: "CC BY 4.0"
accessed: "2026-10-14"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Agent Evaluation Reliability: More Tasks Won’t (Always) Fix An Agent Leaderboard

## Provenance

Imported from `dot 2026-10-14/Agent Leaderboard Reliability - More Tasks Cannot Resolve Every Measurement Facet.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, submitted September 30, 2026; bibliography helper rate-limited.](https://arxiv.org/html/2610.00651v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Both sampled blocks hold; the sparse incidence graph limits the interpretation.

Primary arXiv page confirms submitted date and author list despite bib429.

## Facts

- HAL covers 54 models and 13 scaffolds over nine benchmarks, with two or three "Agent Scaffolds" per benchmark (Table 2). As of September 30, 2026 v1; original analysis of an incomplete model–scaffold–benchmark observation graph. ^f1

- Estimated fixed-system ranking reliability ranges .935–.994, compared with .148–.841 for the "underlying model" after marginalizing scaffold uncertainty (§5.1; abstract summary). As of September 30, 2026 v1; original latent-scale generalizability coefficients, not task-success or safety probabilities. ^f2

## Views

Attributed to Hardy, Michael; Azam, Ruhana; Reuel, Anka; Kochenderfer, Mykel; Koyejo, Sanmi. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors argue more tasks cannot remove scaffold-conditioned uncertainty. Library inference: persuasive design logic, conditional numerical ceiling. Selected scaffolds, competitor populations and sparse bridges limit extrapolation; partial pooling does not correct selective reporting. Projected cost savings are not realized savings. Distinguish system selection, underlying-model comparisons and absolute capability thresholds. Repeat-run execution and grading variation remain incompletely separated. Broader coverage helps only when new conditions represent the deployment question. ^v1

## Summary

Hardy and colleagues apply generalizability theory to agent leaderboards in which scores depend jointly on a language model, its scaffold, and the benchmark tasks. Their principal dataset contains 54 models and 13 scaffolds across nine benchmarks, but only two or three scaffolds occur on a typical benchmark. Model and scaffold coverage is incomplete, although shared observations provide bridges for partial separation of effects.

The central result is that the intended comparison changes the apparent reliability. Ranking a fixed model-and-scaffold system yields coefficients from 0.935 to 0.994, while trying to rank underlying models across scaffold uncertainty yields0.148 to 0.841. Adding more tasks under the same sparse scaffolding arrangement therefore cannot resolve every source of uncertainty. The paper recommends identifying whether the decision concerns a particular deployed system, a model averaged across scaffolds, or an absolute capability threshold before purchasing additional evaluations.

This is useful design logic, but the numerical ceilings depend on the modeled variance structure, selected competitors, and observed scaffold connections. Partial pooling cannot recover conditions systematically absent from public reports or guarantee that sampled scaffolds represent future deployment. The quantities are latent ranking-reliability coefficients rather than operational success probabilities.

## Key numbers

- 54 models;13 scaffolds; nine benchmarks; two–three scaffolds per benchmark (Table 2).
- Fixed-system coefficients.935–.994; underlying-model coefficients.148–.841 (§5.1).

## Methods and limits

- Incomplete selectively reported incidence graph and sparse scaffold coverage.
- Reliability is conditional on the modeled facets and target ranking.
- Projected cost savings and latent reliability are not demonstrated deployment assurance.

## Source check

- Generalizability projections are modeled estimates, not realized evaluation-budget savings.
- First submission date verified from the primary arXiv abstract/history page; bibliography helper remains pending after HTTP429/503.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims. The current registry title is "Agent Evaluation Reliability: More Tasks Won't (Always) Fix An Agent Leaderboard"; the existing filename and older-version reading record are retained.
