---
type: source
kind: post
title: "Logit ROCs: Monitor TPR is linear in FPR in logit space"
author: ["Staley, Kerrick", "Bhatt, Aryan", "Stastny, Julian"]
issued: 2026-04-12
publisher: "Redwood Research"
link: "https://www.redwoodresearch.org/blog/logit-rocs-monitor-tpr-is-linear"
tier: 2
bib: page
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Logit ROCs: Monitor TPR is linear in FPR in logit space

**Provenance.** Read [primary post](https://www.redwoodresearch.org/blog/logit-rocs-monitor-tpr-is-linear) and appendix with a reader. Earlier [blog URL](https://blog.redwoodresearch.org/p/logit-rocs-monitor-tpr-is-linear) is the same work.

**Who is behind it.** Redwood control researchers; original distribution-fitting analysis of their benchmarks.

## Facts

- Experiment includes "400" attack trajectories per each of four objectives; benign sampling uses 1,896 successful trajectories, reduced to 948 (Appendix); original, April 2026. ^f1
- LinuxArena comparison uses "96" honest and 111 attack trajectories (LinuxArena); original, April 2026. ^f2
- Human-curated attacks produce an "inherently multimodal" score distribution, breaking the relationship (Limitations); original counterexample, April 2026. ^f3

## Views

- Authors propose fitted tail estimates at scarce realistic audit budgets, while questioning future-model transfer (Conclusion); no universal claim. ^v1

## Summary

For fixed agents, objectives and monitors, attack-versus-benign scores often follow an approximately linear relationship after logit transformation. Logistic-mixture fitting can estimate sparse false-positive tails more efficiently than raw counts. Shard comparisons test predictive value against fuller data; direct estimates improve with sufficient observations. The pattern weakens on LinuxArena and curated heterogeneous attacks.

## Key numbers

400 attacks/objective; LinuxArena 96/111 (^f1–^f2).

## Methods and limits

True positives count attack trajectories; false positives count benign actions. Tail fitting cannot establish robustness against adaptive selection.
