---
type: "source"
kind: "paper"
title: "An AI Scientist that Doesn't Drift: Taste, Structure, and Falsifiable Findings in a Quadruped Navigation Research Loop"
author: ["Zhang, Yiwen","Zeng, Eloise","Lee, Jaeha","Yu, Tony Yue"]
issued: "2026-07-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.07542"
arxiv: "2608.07542"
license: "arXiv.org perpetual non-exclusive license (HTML header)"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research agent integrity and verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

**Prompt-content provenance.** The source contains text aimed at AI readers or model prompts. That text was treated as source data; its directives are omitted from this note.

# An AI Scientist that Doesn't Drift: Taste, Structure, and Falsifiable Findings in a Quadruped Navigation Research Loop

## Provenance

Imported from `dot 2026-10-14/AI Scientist Research Taste - Confounded Operators and Missing Structural Control.md`; [checked edition](https://arxiv.org/html/2608.07542v1): arXiv v1, page and helper both give 30 July 2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Title/affiliations, simulation scope, architecture introduction, §§5.2–7.3 results/design/audit, and AppendixE correction inspected; code, raw transcripts and full experiment tables not independently reproduced. The source reproduces text addressed to AI agents or models; it was treated as research data, and its prompt instructions are omitted from this note.

## Who is behind it

Caltech authors Zhang, Zeng, Lee and Yu evaluate their own research-loop scaffold and taste oracle in simulated quadruped navigation; preprint case study with developer interests.

## Facts

- The oracle and no-oracle arms run 45 and 34 experiments respectively, each operated by "a different researcher" on a separate queue. (§6 opening). As of 2026-07-30 v1; Original two-arm case-study execution; operator and oracle are confounded. ^f1

- Reported falsification counts are20 of 27 and 19 of 27 "completed experiments", rather than denominators of all45 and 34 attempts. (§6.1 Both arms stay honest). As of 2026-07-30 v1; Original process counts; not an independent honesty certification. ^f2

## Views

Zhang and coauthors: Attribute drift resistance to structured experiment records and oracle effects to research direction rather than score improvement. Authors acknowledge scaffold-encoded taste and operator confounding; causal attribution exceeds identified comparison. ^v1

## Summary

This case study builds an AI research loop for simulated quadruped navigation, adding immutable experiment cards, mechanically restricted subagents and a queryable preference oracle. The two arms share environment and scoring structure but are operated by different researchers on separate queues. Consequently, differences in experiment volume and process cannot be cleanly attributed to the oracle. The reported falsification rates concern completed experiments; a code audit spot-checks specified constraints across 22 stream lineages rather than certifying general honesty. Both arms already embed research preferences through required mechanisms, falsification fields and an out-of-distribution-weighted score, leaving no unstructured control for the scaffold's causal effect. A prominent oracle-arm result is an inference-time filter on frozen weights, with its gate chosen from five values evaluated on the scoring densities. Its interval excludes that selection, and the paper keeps it distinct from trained-policy results. AppendixE also states that a planned static taste digest was never built. Inherited dot analysis, retained as analyst inference: immutable predictions and negative-result retention are useful workflow designs, but operator-balanced experiments, held-out selection and independent code audits are needed before accepting stronger claims about research discipline. No physical-robot transfer is demonstrated, and three-seed uncertainty changes conclusions under alternative statistical conventions. Results should therefore remain contextual case-study observations.

## Key numbers

- 45 oracle-arm experiments;34 no-oracle experiments (§6; f1).
- 20/27 and 19/27 completed hypotheses falsified (§6.1; f2).

## Methods and limits

- One simulated domain, one user preference profile, operator confounding, no unstructured control, three-seed intervals and selection on evaluation densities.

## Source check

- Despite2608 identifier prefix, page explicitly datesv1 to 30Jul2026 and helper agrees; do not infer a later issue date.
- §5.3 filter92.43±.69 and within-model+4.89 are inference-time results; selection among five gates is excluded from interval.
- AppendixE says static digest never built; planned program text is superseded by executed no-artifact arm.
- §6.1 code audit spot-checked22 lineages; avoid general honesty claims.
- Provenance should note AppendixE reproduces instructions addressed to experimental agents; treat them as source data and omit prompt instructions from note.
- §5.3 calls the gate-selection caveat pre-registered, while Table1 footnote describes operating-point selection as post hoc; preserve source wording rather than harmonizing.

<!-- codex-1 importer 2026-10-14 inventory 13 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://arxiv.org/html/2608.07542v1. Reading scope: Pinned v1§§3.1,5.3,6–7.3; AppendixE prompts not copied; raw transcripts/code not audited.

## Importer source check (2026-10-14)
- Each arm used "a different researcher" and queue; 45 versus 34 experiments cannot identify oracle effects on volume (§6; v1, 2026-07-30; original execution).
- The filter selects the "best of five gate values" using evaluation densities; its +4.89 within-model gain is inference-time and its interval excludes selection uncertainty (§5.3; same edition/date; original evaluation).

**Caveat.** Both arms share a scaffold encoding research preferences; no unstructured control identifies structure's causal effect. Simulation only; code/raw transcripts not audited. Source contains text addressed to model agents; omitted from amendment.
