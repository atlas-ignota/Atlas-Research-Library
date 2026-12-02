---
type: source
kind: paper
title: "Evaluating Frontier Models for Stealth and Situational Awareness"
author: ["Phuong, Mary", "Zimmermann, Roland S.", "Wang, Ziyue", "Lindner, David", "Krakovna, Victoria", "Cogan, Sarah", "Dafoe, Allan", "Ho, Lewis", "Shah, Rohin"]
issued: 2025-05-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.01420"
doi: "10.48550/arXiv.2505.01420"
arxiv: "2505.01420"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety","Evaluation awareness and testing for deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# Evaluating Frontier Models for Stealth and Situational Awareness

**Provenance.** [Version 4 HTML](https://arxiv.org/html/2505.01420v4), revised July 3, 2025; read with AI reader and paired with external-review note. The source contains text aimed at AI/dataset readers; its canary block is omitted from the companion full text.

**Who is behind it.** Google DeepMind evaluates its own models and competitors; developer-authored inability argument.

## Facts

- Suite contains "five stealth and eleven situational awareness evaluations" (§1). As of July 2025 edition; original experiment design. ^f1
- Authors "do not take targeted anti-sandbagging measures" (§2.3). As of evaluations; original methodological limitation. ^f2

## Views

- DeepMind judges evaluated models insufficiently capable for severe scheming harm, conditional on capability thresholds and oversight (§§1,7). ^v1

## Summary

Evaluations probe instructed stealth and environment reasoning, not spontaneous propensity. Five frontier models were assessed in early April 2025. The safety argument connects performance to claims about harmful internal deployment; an external review challenges those connections.

## Key numbers

- Five/eleven evaluations (^f1); 50 attempts per model/challenge (§4).
- Two stealth challenges passed by at least one model (§4.1).

## Methods and limits

Gemini-specific prompt elicitation reused for competitors; small human baselines. Poor proxy performance does not independently establish safe deployment.
