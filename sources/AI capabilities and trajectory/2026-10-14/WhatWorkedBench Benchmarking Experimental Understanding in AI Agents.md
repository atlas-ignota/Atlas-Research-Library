---
type: "source"
kind: "paper"
title: "WhatWorkedBench: Benchmarking Experimental Understanding in AI Agents"
author: ["Ning, Jingjie", "Li, Xueqi", "Kong, Yibo", "Li, Dongting"]
issued: 2026-09-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.27490"
doi: "10.48550/arXiv.2609.27490"
arxiv: "2609.27490"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# WhatWorkedBench: Benchmarking Experimental Understanding in AI Agents

## Provenance

Imported from `dot 2026-10-14/WhatWorkedBench - Optimization Success Does Not Establish Experimental Understanding.md`. Two quoted fact blocks were checked against [arXiv v1, September 23, 2026.](https://arxiv.org/html/2609.27490v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- The catalog has 36 tasks from 30 sources across eight workflow families and "1248 configuration records" (§4). Fixed seeds/cohorts define reference outcomes; agents receive two free anchors plus budgeted new measurements. As of September 23, 2026; original deterministic experimental benchmark. ^f1

- At eight new measurements, pair-effect ridge chooses 15 of 22 optima but yields only "three strict" reconstructions (§6.1). Strict reconstruction requires every conditional-effect error to be at most 10% of response range. As of September 23, 2026; original numerical-control baseline, not an agent score. ^f2

## Views

Attributed to Ning, Jingjie; Li, Xueqi; Kong, Yibo; Li, Dongting. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors propose measuring acquired intervention knowledge separately from optimization. Useful distinction; limited evidence about open-ended scientific discovery. Frozen binary-option workflows, API failures, supplied ridge helpers and zero-scored non-delivery constrain interpretation. Code visibility alone did not consistently improve results. Not a measure of laboratory-wide R&D automation. ^v1

## Summary

WhatWorkedBench separates discovering a good experimental configuration from understanding how its components affect the outcome. Agents inspect code, purchase a limited number of measurements and submit predictions for every configuration. Exhaustive CPU execution provides reference outcomes, allowing evaluation of conditional effects, interactions, configuration choice and artifact delivery rather than only the best achieved score.

The catalog spans 36 tasks, 30 data sources and eight workflow families. Seeds, implementations and evaluation cohorts are fixed, and agents receive two anchor measurements before spending the query budget. In numerical controls on twenty-two four-factor sources, pair-effect ridge at eight new measurements chooses fifteen optima but passes strict effect reconstruction on only three. A strict pass requires every effect estimate to stay within the stated tolerance, so successful optimization and faithful causal reconstruction can diverge sharply.

The authors also analyze the inference applied to acquired observations. Fitting a Gaussian process to the same agent measurements improves recovery, showing that poor understanding can arise after useful data collection. Additional experiments test whether recognizing code equivalences is translated into consistent prediction tables. These components address different failure modes: choosing measurements, fitting a response surface and applying known structural constraints.

The benchmark offers a useful diagnostic for claims that an AI agent understands its experiments. However, deterministic low-dimensional workflows differ from noisy laboratory work and open scientific inquiry. Some analyses are retrospective, and numerical-control results should not be mislabeled agent performance. Code and experiment artifacts require independent replication before treating the reported methods as established remedies.

## Key numbers

- 36 tasks, 30 sources, eight workflow families, 1248 configurations, two free anchors (f1).
- Eight new measurements;15/22 optima and three strict reconstructions;10% effect-error tolerance (f2).

## Methods and limits

- Deterministic enumerable workflows; configuration choice and strict effect recovery measure different endpoints.
- Numerical-control baselines distinct from agent results; retrospective and prospective cohorts differ; no laboratory transfer established.

## Source check

- Carnegie Mellon and Tsinghua authors; author-built benchmark. Draft reports AI assistance; disclosure not yet independently located.
- Quotation repair: source line wraps between three strict and reconstructions; retained short exact quote avoids claiming a contiguous three-word quote.
- Same-observation Gaussian-process postprocessing improves effect recovery; retrospective original cohort and prospective additional cohort differ. Extra inference quality is distinct from buying better observations.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
