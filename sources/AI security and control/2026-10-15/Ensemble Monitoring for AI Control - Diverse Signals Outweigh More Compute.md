---
type: "source"
kind: "paper"
title: "Ensemble Monitoring for AI Control: Diverse Signals Outweigh More Compute"
author: ["Koran, Eugene","Yun, Yejun","Tetef, Samantha","Arnav, Benjamin","Bernabeu-Pérez, Pablo"]
issued: "2026-05-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.15377"
arxiv: "2605.15377"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Ensemble Monitoring for AI Control

## Provenance
Read arXiv v1 methods, datasets, Table 1 and limitations, with a delegated reader checking transfer and threshold analyses. Found by AI-control correlated-monitor search. Bib verified the record. Ensemble Monitoring for AI Control - Diverse Signals Outweigh More Compute - Full text

## Who is behind it
Eugene Koran, Yejun Yun and Samantha Tetef list SPAR; Yun also Yale. Benjamin Arnav and Pablo Bernabeu-Pérez affiliations are TBD in the paper. No funding declaration identified in inspected sections. Researcher-built monitors and benchmark, not a provider deployment audit; preprint, with no adaptive adversary tested.

## Facts
- Twelve monitors all use GPT-4.1-mini with different prompts or fine-tuning. The APPS test has 172 attacks and 1,203 honest programs (§§3–4.1), and monitor-score correlation is “computed on attack (backdoored) samples only” (§3.2). As of May 2026; original code-backdoor experiment, not independently developed model families. ^f1
- Normalized partial AUROC for FPR≤10% is .7226 for one baseline, .7621 for three baseline samples and .8160 for the best diverse trio (Table 1). The text labels subset selection “test-selected, optimistic upper bound” (Fig.4). As of May 2026; original results, with test-selection bias. ^f2
- The lowest-correlation trio scored “0.717” pAUC, below the median trio's .769 (§5.4). As of May 2026; original analysis showing diversity alone is insufficient when individual monitors are weak. ^f3

## Views
- Koran and colleagues argue strong individual monitors plus complementary signals improve control cost-effectively. Their 2.4× headline is the ratio of gains above baseline, not a 2.4× probability of detection. They explicitly state: “We did not red-team our ensembles against an adaptive adversary” (§6.3). ^v1

## Summary
The monitors inspect code solutions that pass ordinary task tests while containing backdoors. Prompted and fine-tuned variants provide different signals, aggregated into an ensemble. The best tested trio improves partial AUROC more than spending the same number of model samples on an unchanged prompt. APPS-selected ensembles also transfer gains to independent BigCodeBench-Sabotage sets, including an eleven-attack-type dataset.

This positive result does not contradict N-version dependence. It demonstrates useful empirical complementarity without assuming statistical independence, even within one base model. Conversely, merely selecting the least correlated monitors performs poorly if individual quality is neglected.

Selection and calibration limit the magnitude of the claim. Main best-subset comparisons use test performance and are optimistic. At nominal target 1% FPR, the reported recall comparison does not have matched realized false-positive rates: baseline .75% versus best trio 2.91% (Appendix D). The central pAUC comparison is therefore preferable to quoting the recall pair as a fixed-review-budget gain. Short coding tasks, successful backdoor selection, nonadaptive attackers and one base-model family do not establish safety in long-horizon strategic deployments.

## Key numbers
- 12 monitors; test 172 attacks +1,203 honest; training 1,936 and validation 482 (§4.1; f1).
- pAUC .7226 / .7621 / .8160, FPR≤10% (Table 1; f2). Lowest-correlation trio .717 versus median .769 (§5.4; f3).
- Transfer sets each contain 500 attacks and 500 honest solutions (§4.1); these are benchmark class balances, not attack prevalence.

## Methods and limits
- Attack-only Pearson correlation of continuous scores differs from binary joint-miss probability. Test-selected subsets, narrow coding domain, single base family and no adaptive red-team limit safety claims.
