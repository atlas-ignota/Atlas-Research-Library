---
type: "source"
kind: "paper"
title: "Calibration-Family Overfit: Why Trusted Sabotage Monitors Don't Transfer Across Lineages"
author: ["Pinto, Lucas"]
issued: "2026-07-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.06596"
doi: "10.48550/arXiv.2607.06596"
arxiv: "2607.06596"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Monitoring and intervention for internal AI agents","Sabotage of AI research and oversight"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Calibration-Family Overfit: Why Trusted Sabotage Monitors Don't Transfer Across Lineages

## Provenance

Imported from `dot escher 2026-10-15/Calibration-Family Overfit - Attempt Detection and Transfer Exceptions.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Independent researcher Lucas Pinto reports his own evaluation; publication incentives, no independent replication established.

## Facts

- An embedding/logistic monitor across four open-model families reports “strict leak-free” own-family AUROC interaction, net of row/column effects: +0.172 (95% CI [0.158, 0.185]); 600 transcripts/family/mode before attrition (§§2–4.1, Table 2b). As of 2026-07-06; original source statement. ^c2imp20261015-13-f1

- Endpoint: “attack attempts”, not successful sabotage (§2). Successful-backdoor own/cross-family AUROCs approach “1.0”; only GPT-5 meets the 50-positive gate (§4.1). As of 2026-07-06; original source statement. ^c2imp20261015-13-f2

## Views

Author advocates cross-family matrices (§5). Library inference: transfer fragility establishes neither stopped sabotage nor universal monitor failure. ^c2imp20261015-13-v1

## Summary

The evaluation separates attempted sabotage from successful sabotage and reports a monitor advantage for its own model lineage. That is evidence about transfer under the study's transcript and label construction. It is not a measurement of all completed sabotage stopped in deployment. Smaller successful-backdoor subsets and task-held-out uncertainty constrain interpretation. The useful operational implication is to demand a cross-family evaluation matrix and a clearly defined endpoint before relying on a monitor trained or calibrated on one lineage.

## Key numbers

- An embedding/logistic monitor across four open-model families reports “strict leak-free” own-family AUROC interaction, net of row/column effects: +0.172 (95% CI [0.158, 0.185]); 600 transcripts/family/mode before attrition (§§2–4.1, Table 2b). As of 2026-07-06; original source statement.

- Endpoint: “attack attempts”, not successful sabotage (§2). Successful-backdoor own/cross-family AUROCs approach “1.0”; only GPT-5 meets the 50-positive gate (§4.1). As of 2026-07-06; original source statement.

## Methods and limits

60/40 task-held-out split; 1,000 task-cluster bootstraps (§§2–3). Later rosters are post hoc (Appendix A). Passive, not adaptive attacks. Successful-backdoor slice: GPT-5/Grok/DeepSeek/Sonnet 50/41/15/7 positives (§4.1).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2607.06596v3
