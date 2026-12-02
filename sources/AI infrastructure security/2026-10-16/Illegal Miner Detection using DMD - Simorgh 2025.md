---
type: "source"
kind: "paper"
title: "Illegal Miner Detection based on Dynamic Mode Decomposition and Unsupervised Machine Learning Algorithms"
author: ["Simorgh, Alireza","Khandani, Khosro","Amiri, Maryam"]
issued: "2025-06-01"
publisher: "Journal of Green Energy Research and Innovation"
doi: "10.61186/jgeri.2.2.79"
link: "http://dx.doi.org/10.61186/jgeri.2.2.79"
license: "CC BY-NC 4.0"
tier: 1
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Undeclared compute discovery and mining enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Illegal Miner Detection based on Dynamic Mode Decomposition and Unsupervised Machine Learning Algorithms

**Provenance.** Final publisher PDF read; DOI bib verified. Earlier [2024 preprint](https://doi.org/10.21203/rs.3.rs-4513527/v1) is another version, not another study. Final header is 2(2):79–88 despite its cover's citation typo. [Publisher](https://jgeri.araku.ac.ir/article_722300.html).

**Who is behind it.** Arak University engineering/computing authors evaluate their own models on Markazi utility data.

## Facts

- "58 labeled subscribers": 41 positive/17 negative, sampled every "15 minutes" (§3.1,p.83). Original utility dataset, published 2025; no inspection-label protocol reported. ^f1
- Best unsupervised accuracy: "this accuracy was evaluated at 74%"; supervised: "85%" (§4,p.85). AMI-only comparisons were 62%/79%. Original retrospective classifications, not raid yield. ^f2

## Views

- Authors recommend combining dynamic-mode features with metering data, motivated by scarce labels (§§3–5); no external validation. ^v1

## Summary

Power factors, active/reactive power and decomposition features feed clustering and supervised models. Selected-set majority baseline is 41/58=70.7% (reader calculation); 74% requires that context.

## Key numbers

Sample and reported accuracies: f1–f2.

## Methods and limits

No specified held-out split, monitoring dates, operating durations, site/MW totals or enforcement recall. Plots do not yield reliable exact FPR/recall in extraction. Utility, coauthor and identical sample counts suggest overlap with [[Illegal Miner Detection based on Pattern Mining - INBORN]], not independent field evidence.
