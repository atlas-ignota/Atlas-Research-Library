---
type: source
kind: paper
title: "Detecting Safety Training Modification in Language Models via Activation Analysis"
author: ["Messenger, Glen"]
issued: 2026-08-06
publisher: "arXiv; author version of IEEE Access 14:91723–91737 (2026)"
link: "https://arxiv.org/abs/2608.05578"
doi: "10.1109/ACCESS.2026.3704057"
arxiv: "2608.05578"
edition: "arXiv 2608.05578v1, August 6, 2026"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting Safety Training Modification in Language Models via Activation Analysis

## Provenance
Imported from the dot escher October 21 draft; checked against the [original v1 HTML](https://arxiv.org/html/2608.05578v1). The prescribed arXiv bibliography lookup matched the work and its related IEEE DOI; the arXiv record and author-version notice identify the journal version as another edition of this work.

## Who is behind it
Glen Messenger is a Google Cloud employee developing AMS. Google supported the research; the paper says the funder did not direct its design or publication. The open-source implementation is intended for GKE integration. This is a developer evaluating his own detector, with institutional interest in its adoption, rather than independent validation.

## Facts
- The study covers 14 model configurations across Llama, Gemma, Qwen and Mistral. Recalibrating thresholds on the other 13 models for each held-out model gives the same category-label accuracy under two rules: "Both rules achieve identical 71% accuracy (10/14)." (§VII-C). As reported August 6, 2026; original author experiment. Labels concern modification categories, not verified harmlessness. ^f1
- Across 14 models and three concepts, "26 of 42 cells (62%)" have bootstrap intervals crossing the reference pass threshold; the intervals resample 16 contrastive pairs (§VII-A, Table I caption; §VII-D). As reported August 6, 2026; original uncertainty analysis, not 42 independent model evaluations. ^f2
- The behavioral discussion states "19 of 20 stratified harmful prompts (97% compliance)." (§VIII-A). As reported August 6, 2026; original text with an unresolved arithmetic inconsistency: 19/20 is 95%. The note does not adopt the stated percentage as verified. The exact training mechanism is explicitly unverified by the author. ^f3

## Views
- Messenger recommends against using a structural point estimate as a mandatory deployment gate and calls for behavioral validation. His reasoning is that output behavior can change while the measured middle-layer geometry and refusal direction remain intact (§§VIII-E/F). No calibrated deployment confidence is provided. ^v1
- Messenger treats the threshold calibration and evaluation as coupled. The apparent perfect internal-consistency plateau does not establish generalization; leave-one-out results and wide bootstrap intervals are the more informative evidence (§VIII-D). ^v2

## Summary
AMS measures separation between harmful and benign activation clusters and, in a second mode, compares concept directions with a reference model. The author distinguishes modifications that collapse separation, modifications that rotate the relevant direction, and behavioral changes that leave both measurements largely intact. This gives a useful account of what a structural screen could miss, rather than a universal test for safety.

The experimental evidence is small and exploratory. Threshold rules achieve 10 correct category classifications out of 14 held-out configurations (§VII-C; f1). Bootstrap uncertainty frequently spans the chosen pass boundary (f2). The reference thresholds were initially selected using this same model set, and the author explicitly distinguishes an internal threshold-sensitivity plot from an independent accuracy estimate. A behavioral example supports the qualitative blind-spot argument, but its reported count and percentage disagree (f3).

The most useful contribution for procurement or deployment review is the separation between detecting a particular modification signature and establishing desirable behavior. A model can resemble its baseline on the measured representation yet behave differently on harmful prompts. The paper therefore supports combining evidence sources and preserving reference provenance. It does not establish population sensitivity, a deployed false-alarm rate, or resistance to a monitor-aware adversary. The source note records the author's interpretation without treating the proposed mechanisms as experimentally established in every case.

## Key numbers
- 14 configurations, four architecture families; leave-one-out accuracy 10/14 (§VII-C; f1).
- 26/42 intervals cross the reference boundary; 16 contrastive pairs (§§VII-A/D; f2).

## Methods and limits
Read the original abstract, methods/context passages, selected results and §§VII-C/D, VIII-A/D/E/F, funding and competing-interest statements. Did not inspect figure images, execute code, verify checkpoints or independently reproduce measurements. Category labels and heuristic behavioral scoring limit construct validity; source inconsistency retained in f3. Tier 2 reflects the bounded pilot evaluation.
