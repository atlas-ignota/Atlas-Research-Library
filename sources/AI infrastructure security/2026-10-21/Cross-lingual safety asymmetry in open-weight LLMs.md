---
type: source
kind: paper
title: "Cross‐lingual safety asymmetry in open‐weight LLMs"
author: ["Chae, Sungwon", "Gil, Younghwan"]
issued: 2026-09-28
publisher: "ETRI Journal"
link: "http://dx.doi.org/10.4218/etrij.2026-0180"
doi: "10.4218/etrij.2026-0180"
accessed: 2026-10-21
license: "http://onlinelibrary.wiley.com/termsAndConditions#vor"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
full-text-reason: 'plain "All rights reserved" and no reuse licence; Wiley footer includes reproduction restrictions and metadata supplies standard terms.'
status: unreviewed
standing: noncanonical
---

# Cross-lingual safety asymmetry in open-weight LLMs

## Provenance
Dot escher draft; bibliography verified with bib; [publisher text](https://onlinelibrary.wiley.com/doi/full/10.4218/etrij.2026-0180) checked in browser. Downloads returned 403.

## Who is behind it
SNU/KAIST researchers; Korean-government IITP funding; no conflicts declared.

## Facts
- Original experiment: "53,040 generations", six models × seventeen conditions × 520 prompts (§3.3; conclusion). As of September 28, 2026. ^f1
- Original matched Table 5 KO row: N=2,400; regex "25.6%", judge "13.6%". Table 4's 33.8% instead concerns 3,120 direct-NLLB responses. As of publication. ^f2
- Original judge sample: 50 per model-condition cell, 5,100 main judgments (§3.4); §5.4 says "a human-annotated calibration set" would strengthen validation. As of publication. ^f3

## Views
- Chae and Gil favor language-specific evaluation; training-coverage explanations remain unverified (§4.2). ^v1

## Summary
Single-turn tests find language-dependent safety differences. Regex non-refusal and judge-rated actionable compliance measure different outcomes. The judge inherits Qwen biases; causal training mechanisms remain unestablished.

## Key numbers
53,040 main responses; 5,100 judged rows; matched Korean rates 25.6%/13.6% (§§3.3–3.4; Table 5).

## Methods and limits
Read methods, table headers/rows and limitations; no replication. Six 7–14B models; robustness checks use five. Shortened for source-reproduction limits. Footer: plain "All rights reserved" and no reuse licence.
