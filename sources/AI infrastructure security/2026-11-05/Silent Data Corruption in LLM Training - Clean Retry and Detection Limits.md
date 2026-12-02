---
type: "source"
kind: "paper"
title: "Exploring Silent Data Corruption as a Reliability Challenge in LLM Training"
author:
  - "Altenbernd, Anton"
  - "Wiesner, Philipp"
  - "Kao, Odej"
issued: "2026-04-01"
publisher: "arXiv"
arxiv: "2604.00726"
link: "http://arxiv.org/abs/2604.00726"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2604.00726v1"
---

# Exploring Silent Data Corruption as a Reliability Challenge in LLM Training

## Provenance
Read arXiv v1 experimental setup, detection/evaluation and limitations, including structured Table I row/column cells. Found through the dot draft. Artifacts were not executed. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
TU Berlin researchers Anton Altenbernd, Philipp Wiesner and Odej Kao evaluate their own detector and recomputation method using controlled faults on one GPU. This is a laboratory study, rather than a field incident dataset.

## Facts
- LLaMA models with 60M, 350M and 1.3B parameters were trained for 10,000 steps with 12, six and three initialization seeds, respectively. Recomputed runs match baseline mean losses at reported precision; injected-fault runs have higher means. Structured Table I cells and MathML values were checked. Exact excerpt: "All models were trained for 10,000 steps" (§VII-B/Table I).  As of arXiv v1, 1 April 2026. Original controlled evaluation; equality at reported precision is not identical trajectories. ^f1
- During recomputation, the fault injector was not reactivated; recovery results therefore assume a clean retry rather than demonstrating persistent-fault resilience. Exact excerpt: "fault injection was not reactivated during recomputation" (§VII-B).  As of v1 experiments. Original explicit experimental condition. ^f2
- At sensitivity alpha = 0.05, the authors observed no false positives in baseline training. Higher sensitivity causes more unnecessary recomputation; conventional recall and F1 are omitted because many injected faults are masked. Exact excerpt: "no false positives were observed during baseline training" (§VII-A–B).  As of v1 experiments. Original observed condition, not a universal false-positive guarantee. ^f3
- The authors estimate detection-only overhead around 1%; fault rates are stress-test choices, rather than production frequency estimates. Exact excerpt: "intended as stress tests" (§VII-C).  As of v1 experiments. Original overhead measurement/experimental scope; not total recovery overhead. ^f4

## Views
- Altenbernd, Wiesner and Kao: They argue recomputing the latest corrupted training step can mitigate harmful updates at bounded overhead, but frequent faults may make device replacement unavoidable. Distributed operation is discussed but not experimentally evaluated. (§VII-C–D). ^v1

## Summary
This controlled study injects faults into GPU matrix-multiplication computations during LLaMA pretraining and tracks how corruption propagates into gradients and optimizer updates. A proposed anomaly detector triggers recomputation of the recent step. Across models with 60M to 1.3B parameters, injected faults raise final evaluation loss while recomputation keeps reported mean loss close to baseline. The experiment explicitly disables the injector during recomputation, so it tests clean retries rather than recurring corruption of the retry itself. Sensitivity trades missed faults against unnecessary recomputations; the claimed roughly 1% cost is detector overhead rather than a complete recovery-cost figure. The experiments use one L40S, LLaMA and AdamW, with no distributed evaluation. Reported injection rates are stress tests and do not estimate production fault prevalence.

The experiment covers 60M, 350M and 1.3B parameter models, trained for 10,000 steps with twelve, six and three seeds respectively (§VII-B). Matching recomputation and baseline means are equality at reported precision, not proof of identical training trajectories. At the selected sensitivity no baseline false positives were observed; increasing sensitivity raises unnecessary recomputation (§VII-A–B). Conventional recall and F1 are omitted because many injected errors have no harmful effect, leaving the harmful-error miss rate unresolved. These limits distinguish clean-retry mitigation from detection completeness and from fixing a persistent underlying hardware problem.

## Key numbers
- LLaMA models with 60M, 350M and 1.3B parameters were trained for 10,000 steps with 12, six and three initialization seeds, respectively. Recomputed runs match baseline mean losses at reported precision; injected-fault runs have higher means. Structured Table I cells and MathML values were checked. (§VII-B/Table I).
- At sensitivity alpha = 0.05, the authors observed no false positives in baseline training. Higher sensitivity causes more unnecessary recomputation; conventional recall and F1 are omitted because many injected faults are masked. (§VII-A–B).
- The authors estimate detection-only overhead around 1%; fault rates are stress-test choices, rather than production frequency estimates. (§VII-C).

## Methods and limits
- Controlled intermittent GEMM fault injection on a single L40S GPU, using LLaMA and AdamW with matched seeded baselines. Recomputation assumes a fault-free retry. Other hardware operations, architectures, optimizers and distributed propagation were not validated; experiments were not independently reproduced.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Silent Data Corruption in LLM Training - Clean Retry and Detection Limits - Full text. Complete arXiv v1 HTML article and references. The nonexclusive arXiv distribution licence is not represented as a reuse licence; no additional restrictive notice was found. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
