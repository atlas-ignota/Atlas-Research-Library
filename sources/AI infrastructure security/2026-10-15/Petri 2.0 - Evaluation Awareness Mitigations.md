---
type: source
kind: post
title: "Petri 2.0: New Scenarios, New Model Comparisons, and Improved Eval-Awareness Mitigations"
author: ["Anthropic"]
issued: 2026-01-22
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2026/petri-v2/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Petri 2.0: New Scenarios, New Model Comparisons, and Improved Eval-Awareness Mitigations

**Provenance.** Read official update's methods/ablations/limits.

**Who is behind it.** Anthropic evaluates its auditing framework.

## Facts

Original January 2026 experiments:
- Ten targets, two auditors and three judges test seed rewriting plus realism filtering. Combined Claude results show a "47.3% median relative drop" in verbalized-awareness scores, versus 21.7% seeds-only and 37.2% classifier-only (Results). These are relative reductions. ^f1
- Authors observe "a decrease in unprompted initiative"; mundane context makes honeypots easier to overlook (Results). ^f2

## Views

Anthropic expects reduced unspoken recognition but lacks quantitative evidence (Eval-Awareness Mitigations). ^v1

## Summary

Filtering and seed rewriting work together, while potentially reducing engagement with the risky opportunity.

## Key numbers

47.3% combined; 21.7% seeds; 37.2% classifier (f1).

## Methods and limits

Manual iteration; normalized scores are not calibrated recognition probabilities. No matched deployment validation. Ablation excludes newly added seeds.
