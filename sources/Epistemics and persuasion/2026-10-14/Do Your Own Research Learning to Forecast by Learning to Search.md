---
type: source
kind: paper
title: "Do Your Own Research: Learning to Forecast by Learning to Search"
author: ["Afifi, Yusuf","Kiulian, Artur","Polishko, Anton","Khandoga, Mykola","Naanaa, Hamudi","Krasnobrizha, Alina"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.01955"
arxiv: "2610.01955"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI systems as forecasters"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Do Your Own Research: Learning to Forecast by Learning to Search

## Provenance

Imported from the dot draft `Learning to Forecast by Searching - Model Ranking Gains Still Trail an Uninformative Baseline.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read full main text and appendices. Author-reported workshop acceptance; Future Principle team with training/evaluation credits from Prime Intellect, AWS and Google Cloud. Method-developer incentives; code not reproduced.

## Facts

- Dataset contains "2,113 training and 265 held-out" questions, with later-resolving tests and filtered historical retrieval. §§1–2. Market prices are withheld in the principal comparison. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Trained Qwen scores "0.254 vs. 0.256" for Opus 4.5, lower better. §4. Both exceed the constant-50% forecast's 0.25 loss; this baseline comparison is arithmetic, not a significance test. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Afifi: Afifi and coauthors attribute calibration and search-efficiency gains to learned evidence discipline. Moderate weight within their harness; no displayed confidence interval establishes superiority over Opus's near-tie. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered full main text and appendices. Author-reported workshop acceptance; Future Principle team with training/evaluation credits from Prime Intellect, AWS and Google Cloud. Method-developer incentives; code not reproduced.

Dataset contains 2,113 training and 265 held-out questions, with later-resolving tests and filtered historical retrieval. §§1–2. Market prices are withheld in the principal comparison.

Trained Qwen scores 0.254 vs. 0.256 for Opus 4.5, lower better. §4. Both exceed the constant-50% forecast's 0.25 loss; this baseline comparison is arithmetic, not a significance test.

Authors attribute calibration and search-efficiency gains to learned evidence discipline. Moderate weight within their harness; no displayed confidence interval establishes superiority over Opus's near-tie.

Historical filtering and model-release timing reduce, but do not independently eliminate, leakage. Narrow binary-market selection, no prospective validation, and no demonstrated market outperformance. Reported inference savings exclude training and may omit tool/filter costs. require baseline skill, calibration uncertainty and prospective, cost-complete evaluation before deployment.

Distinguish measured responses from accurate understanding, durable belief change, and consequential decisions. Evaluation should preserve the task, population, comparison, and scoring procedure rather than promote a narrow result into a general claim about epistemic reliability.

## Key numbers

- Dataset contains "2,113 training and 265 held-out" questions, with later-resolving tests and filtered historical retrieval. §§1–2. Market prices are withheld in the principal comparison. (Facts ^f1)

- Trained Qwen scores "0.254 vs. 0.256" for Opus 4.5, lower better. §4. Both exceed the constant-50% forecast's 0.25 loss; this baseline comparison is arithmetic, not a significance test. (Facts ^f2)

## Methods and limits

Historical filtering and model-release timing reduce, but do not independently eliminate, leakage. Narrow binary-market selection, no prospective validation, and no demonstrated market outperformance. Reported inference savings exclude training and may omit tool/filter costs. Analyst: require baseline skill, calibration uncertainty and prospective, cost-complete evaluation before deployment.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2610.01955v1). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

