---
type: "source"
kind: "paper"
title: "Estimating Rare Events in Language Models with Proper Evaluation"
author: ["Parulekar, Nikita Y.","Liu, Anqi"]
issued: 2026-07-20
publisher: "arXiv"
link: "https://arxiv.org/html/2607.18454v1"
doi: "10.48550/arXiv.2607.18454"
arxiv: "2607.18454"
edition: "arXiv v1, 2026-07-20"
accessed: 2026-10-27
tier: 3
areas: ["AI security and control"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Estimating Rare Events in Language Models with Proper Evaluation

## Provenance
Imported the Escher draft and checked original arXiv v1 section 7 and Appendix D.1. Bibliography verified serially with bib.

## Who is behind it
Johns Hopkins researchers evaluate their estimator. The acknowledgment states that Coefficient Giving partially supports the project; the draft had left funding unlocated. Author-run, small-model preprint.

## Facts

- The benchmark uses "independent tokens" and a single target token under deterministic argmax conditions (section 7, Evaluation scope). Original study, 2026-07-20; these are rare-token events, not measured harmful actions. ^f1

- Each estimate is a "single run per (token, distribution, model)" with 2,000 particles and 65,536 calibration activations (Appendix D.1, GA-AMLS configuration). Original configuration, 2026-07-20; calibration is reused across target tokens for each model/distribution pair. ^f2

## Views

- Parulekar and Liu identify fitted Student-t prior mismatch, incomplete MCMC mixing and continuous activations without valid token-sequence counterparts as sources of practical bias (section 7). They do not establish modern-scale or trajectory-level validity. ^v1

## Methods and reading limits
Selected configuration, limitations and funding passages checked; proofs, plots, code and full experimental comparisons not independently audited.
