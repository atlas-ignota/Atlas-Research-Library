---
type: "source"
kind: "paper"
title: "The Challenge of Non-Technical Loss Detection Using Artificial Intelligence: A Survey"
author: ["Glauner, Patrick","Meira, Jorge Augusto","Valtchev, Petko","State, Radu","Bettinger, Franck"]
issued: 2017
publisher: "International Journal of Computational Intelligence Systems"
doi: "10.2991/ijcis.2017.10.1.51"
link: "http://dx.doi.org/10.2991/ijcis.2017.10.1.51"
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

# The Challenge of Non-Technical Loss Detection Using Artificial Intelligence: A Survey

**Provenance.** Published review read; bib verified; [open publisher PDF](https://download.atlantis-press.com/article/25872435.pdf) recovered after DOI challenge. Followed its large-Brazil-study reference to [[Large-Scale Detection of Non-Technical Losses - Glauner 2016]].

**Who is behind it.** Luxembourg/UQAM researchers and CHOICE vendor coauthor; partial Luxembourg National Research Fund support. Reviews include their own industrial work.

## Facts

- Authors observed inspection labels were "not always correct" in preliminary work (§3.3,p.767). Original experience reported in 2017; no error-rate estimate. Bribery and concealment are possible explanations, not measured incidence. ^f1
- The Brazil example uses "~700K Brazilian customers" and "~400K inspection data"; optimized fuzzy/SVM scores approximately 0.55 at 5% fraud (§2.4,p.764). Repeats their 2016 study, subsequently read here; that study's single-point AUC convention matters. ^f2

## Views

- Authors warn "the inspections do not represent the overall population of customers" (§3.4,p.768) and advocate representative inspection-linked benchmarks and evaluation across prevalence. Rationale: selection bias and costly false positives; recommendations, not validated correction. ^v1

## Summary

The review connects algorithm performance to class imbalance, noisy labels, selective inspections, scalability and comparable evaluation. It is not mining-specific.

## Key numbers

Brazil example: f2; no industry-wide detection-rate estimate.

## Methods and limits

Heterogeneous reviewed datasets and metrics cannot be pooled into recall. No covert-compute evasion cost or discovery latency.
