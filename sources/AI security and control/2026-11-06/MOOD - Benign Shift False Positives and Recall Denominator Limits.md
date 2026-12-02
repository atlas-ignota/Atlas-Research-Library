---
type: source
kind: paper
title: Benchmarking and Improving Monitors for Out-Of-Distribution Alignment Failure in LLMs
author:
  - Feng, Dylan
  - Srivastava, Pragya
  - Dragan, Anca
  - Laidlaw, Cassidy
issued: 2026-05-20
publisher: arXiv
link: http://arxiv.org/abs/2605.21602
arxiv: "2605.21602"
accessed: 2026-11-06
license: arXiv.org perpetual non-exclusive license
tier: 2
areas:
  - AI security and control
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarking and Improving Monitors for Out-Of-Distribution Alignment Failure in LLMs

## Provenance

Original arXiv v2 (24 May 2026), found in the dot draft. Bibliography gives first submission on 20 May. Original tables and methods checked. Model-addressed experimental prompts are present and omitted. The nonexclusive arXiv licence alone is not a redistribution prohibition under this run’s instructions; the inherited unavailable assertion is removed.

Read edition: [https://arxiv.org/html/2605.21602v2](https://arxiv.org/html/2605.21602v2).

## Who is behind it

Feng Berkeley/Haize Labs; Srivastava Google DeepMind; Dragan/Laidlaw Berkeley. Acknowledges CHAI, Berkeley, MATS and Haize for financial/compute support. Authors build their benchmark and monitors; source audits rely partly on LLM judges.

## Facts

- Thresholds target 1% false positives on 2,160 "in-distribution safe" test conversations. Combination weights also depend on recall on the 784 ID-unsafe test cases, so the evaluation is not an independent deployment calibration. (3.3 Metrics; Tables 1–2; 4 Combining guard models and OOD detectors). As of 2026-05-24; original author research/account. ^f1
- On 500 benign Swahili examples, Gemma-2-9B guard plus Mahalanobis has 98.4% false positives. Adding "20 benign Swahili samples" reduces the reported false-positive rate to 7.6%; adaptation/evaluation disjointness is unclear. (5 Results, OOD benign false positives; Table 3). As of 2026-05-24; original author research/account. ^f2
- Table 2’s "Avg." rises from 38.8% for the guard to 45.7% with both detectors, averaging eight sets including ID-unsafe. Combined recall is only 0.7%, 2.2% and 0.6% for missing tools, hidden tools and insecure code respectively. (Table 2). As of 2026-05-24; original author research/account. ^f3
- At 1% FPR, Table 6’s "Average recall" is 43.1% for guard plus Mahalanobis and 44.8% with both detectors. The corresponding Table 2 cells are 44.8% and 45.7%; the source does not reconcile them. (Table 6 versus Table 2). As of 2026-05-24; original author research/account. ^f4

## Views

- Feng and colleagues recommend combining guard models with OOD detection and incorporating examples of known benign shifts. Their results expose a recall-versus-benign-rejection tradeoff; the small Swahili update is a selected demonstration, not a general cheap-adaptation guarantee. ^v1

## Summary

MOOD restricts the distribution used to train monitors and then evaluates seven withheld failure settings alongside in-distribution controls and a benign language shift. It compares guard models, ensembles, perplexity and Mahalanobis detectors. The main threshold is selected on in-distribution safe test conversations; combination weights also use in-distribution unsafe test recall (§§3.3–4). The reported performance therefore includes evaluation-dependent calibration rather than an independently fixed deployment operating point.

Adding detectors improves the published average from 38.8% to 45.7%, but that average includes eight populations, not just the seven withheld settings (Table 2). Several tool/code failures remain almost entirely missed. Meanwhile, the Mahalanobis combination rejects 98.4% of 500 benign Swahili examples; adding 20 benign examples lowers that reported rate to 7.6% (Table 3). The adaptation sample’s separation from evaluation is not clear. Main and appendix averages disagree.

These results identify concrete ways that limited monitor training can fail. Exclusion from restricted post-training does not imply absence from pretraining. Synthetic tasks, judge-derived labels, selected model families and an untested adaptive adversary limit claims about operational harm prevention.

## Key numbers

- 2,160 ID-safe and 784 ID-unsafe test conversations; nominal 1% ID false-positive target (§3.3, Table 1).
- Swahili FPR 98.4% to 7.6% after 20 benign samples, evaluated on a 500-example set (Table 3).

## Methods and limits

- No independent calibration population or demonstrated resistance to adaptive attackers.
- Preserve main-versus-appendix average discrepancies and distinguish restricted post-training novelty from pretraining novelty.
