---
type: "source"
kind: "paper"
title: "Stochasticity in Agentic Evaluations: Quantifying Inconsistency with Intraclass Correlation"
author: ["Mustahsan, Zairah","Lim, Abel","Anand, Megna","Jain, Saahil","McCann, Bryan"]
issued: "2025-12-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.06710"
doi: "10.48550/arXiv.2512.06710"
arxiv: "2512.06710"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Stochasticity in Agentic Evaluations: Quantifying Inconsistency with Intraclass Correlation

## Provenance

Imported from `dot 2026-10-14/Agent Evaluation ICC - Reliability Ratios Do Not Validate Accuracy Gains.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, December 7, 2025.](https://arxiv.org/html/2512.06710v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

You.com-affiliated work evaluates its own proposed consistency framework.

## Facts

- Most evaluation configurations use "64 trials per question"; FRAMES uses a random50-question sample and GAIA its165-question validation set, while deep-research comparisons use eight trials (Evaluation Scope and Setup). As of December 7, 2025 v1; original repeated evaluations with different coverage for the expensive deep-research system. ^f1

- FRAMES GPT-5-search accuracy is "77.31%" with ICC .496, while GPT-4o-search accuracy is 63.54% with ICC .735 (Table 3). As of December 7, 2025 v1; original example showing accuracy and intraclass correlation need not increase together. ^f2

## Views

Attributed to Mustahsan, Zairah; Lim, Abel; Anand, Megna; Jain, Saahil; McCann, Bryan. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors recommend reporting accuracy, ICC and within-question variance. Library inference: useful decomposition, but the abstract's requirement that trustworthy accuracy improvements also improve ICC is unjustified. ICC depends on task heterogeneity, not just inconsistency. Equation 3 pools trials for uncertainty, whereas Equation 9 retains task-sampling uncertainty; distinguish estimands before copying formulas. Convergence counts are empirical examples, not universal budgets. ^v1

## Summary

Mustahsan and colleagues propose intraclass correlation as an additional diagnostic for repeated agent evaluations. Rather than treating a single aggregate score as stable, they measure how much variation occurs between questions and how much occurs across repeated trials of the same question. Most configurations receive64 trials per question. FRAMES uses a random sample of 50 questions, while GAIA uses the165-item validation set. More expensive deep-research comparisons use eight trials and different question coverage.

The results show that accuracy and the proposed consistency metric can diverge. On FRAMES, GPT-5 with search scores 77.31% accuracy with ICC 0.496, while GPT-4o with search scores 63.54% with ICC 0.735. A more accurate system therefore need not have a higher ICC. The authors recommend reporting accuracy, correlation and within-question variation together, and they observe substantial uncertainty in repeated outcomes.

ICC is a ratio involving between-question heterogeneity, so it is not a pure measure of reliability independent of the chosen task sample. Different tools, judging, timeouts and question coverage further constrain model comparisons. Repeated trials improve within-item estimates without removing uncertainty about which tasks represent deployment. The draft’s implementation criticism remains an additional lead rather than a reproduced result of this audit.

## Key numbers

- 64 trials per question; FRAMES50 questions; GAIA165; deep-research8 trials (Evaluation Scope).
- FRAMES: GPT-5-search77.31%/ICC.496; GPT-4o-search63.54%/ICC.735 (Table 3).

## Methods and limits

- ICC depends on task heterogeneity as well as within-question noise.
- Unequal tool configurations and deep-research coverage complicate comparisons.
- Raw results and analyzer implementation were not reproduced here.

## Source check

- Both selected facts hold. Numeric quotation replaced table-column label with the verified accuracy value.
- Draft code-level estimator criticism not independently rerun in this audit.
