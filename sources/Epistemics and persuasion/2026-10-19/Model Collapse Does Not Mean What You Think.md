---
type: "source"
kind: "paper"
title: "Position: Model Collapse Does Not Mean What You Think"
author: ["Schaeffer, Rylan","Kazdan, Joshua","Arulandu, Alvan Caleb","Koyejo, Sanmi"]
issued: "2025-03-05"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.03150"
arxiv: "2503.03150"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Synthetic data recursion and model collapse"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Position: Model Collapse Does Not Mean What You Think

**Provenance.** Primary position paper, found through citations while reading the named collapse studies. Read arXiv v2, March 18, 2025, including definitions, methodological comparisons, conclusion and alternative views; bib verified metadata. This is a literature analysis and argument, not a new internet-prevalence study.

**Who is behind it.** Stanford computer-science/statistics researchers and a Harvard collaborator. Schaeffer and Koyejo coauthored the accumulation work; Kazdan coauthored its follow-on. Their synthesis is informed but not independent confirmation of that research program. The paper advocates narrower interpretation of collapse claims and explicitly acknowledges reasonable disagreement about its realism assumptions.

## Facts

- The authors report hand-annotating "twenty-eight prominent prior research publications" and identifying "eight definitions" of collapse (§§1–2; Figure 2). As of arXiv v2; original literature-coding exercise, not a preregistered exhaustive meta-analysis or pooled effect estimate. ^f1
- Their taxonomy separates population-risk growth, asymptotic divergence, variance/mode/tail loss, hallucinated data and altered scaling laws (§2). They emphasize that "Population risk provides a holistic view of performance, but may mask specific failure modes" (§2). As of v2; original conceptual classification supported by their reading of the literature. ^f2
- The review distinguishes full replacement, whole-pool accumulation and downsampling an accumulated pool (§4.1); it explicitly states that "non-population risk-based notions of model collapse have not been connected to assumptions about how data propagate" to the authors' knowledge. As of v2; original characterization of the literature's gap, not proof of absence. ^f3

## Views

- Under their assumed trends of growing compute, better filtering and accumulated datasets, the authors forecast that catastrophic or unbounded average-risk failure is avoidable. They do expect tail or mode loss to remain possible and consequential, particularly for underrepresented groups; the amount and timescale are unresolved (§5). ^v1
- They recommend defining the measured failure and timescale, checking training assumptions, and studying a profile of several degradation types. Their argument rejects equating bounded average loss with preservation of every rare event (§§2–4). ^v2

## Summary

This paper explains why studies can reach apparently opposite collapse conclusions while observing similar behavior. A plateau at an impaired performance level counts as failure under an any-degradation definition but as avoidance under an unbounded-risk definition. The authors trace eight such meanings and argue that each calls for its own evidence. They also separate data retention, changing real-data fraction, training initialization, data quality and generation timescale.

Its central judgment is that commonly discussed catastrophic scenarios depend on conditions unlike the authors' account of frontier pretraining. They consider complete deletion and replacement of original data especially unrealistic and regard accumulation results as more informative. That account is an argued realism premise rather than a private audit of developer practice. The conclusion still regards loss of diversity and rare records as substantive risks. The paper is therefore useful for interpreting both Shumailov and Gerstgrasser, without dismissing all training feedback or treating one conditional theorem as a forecast of inevitable failure.

## Key numbers

- 28 hand-coded prior publications; eight collapse definitions (Fact 1).

## Methods and limits

- This is a position paper with a hand-built taxonomy and evidence-weighting judgments, not an independent large-model replication. Its author overlap with the accumulation studies is material.
- Its discussion of future practice, synthetic growth, filtering and practical timescales contains forecasts; no claim here establishes the actual global training-data mixture.
- Prior-paper numerical examples and theoretical timescale extrapolations were read but not adopted as new empirical facts. Primary setups are recorded in the linked original-paper notes.
