---
type: source
kind: paper
title: "Monitoring Monitorability"
author: ["Guan, Melody Y.", "Wang, Miles", "Carroll, Micah", "Dou, Zehao", "Wei, Annie Y.", "Williams, Marcus", "Arnav, Benjamin", "Huizinga, Joost", "Kivlichan, Ian", "Glaese, Mia", "Pachocki, Jakub", "Baker, Bowen"]
issued: 2025-12-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.18311"
arxiv: "2512.18311"
accessed: 2026-10-13
license: "arXiv perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation","Agent trace integrity and monitorability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Monitoring Monitorability

**Provenance.** Read [v1](https://arxiv.org/html/2512.18311v1), §§2–3 and C.2.3; parallel reader checked scope/labels. Bibliography verified. [December 18 announcement](https://openai.com/index/evaluating-chain-of-thought-monitorability/) is the same work, not another experiment.

**Who is behind it.** OpenAI researchers evaluating their own monitoring/safety approach; some datasets remain private.

## Facts

- Metric g-mean² is "the product" of TPR and TNR; random classification scores 0.25 (Figure 1/§2.1). Original December 2025 definition. ^f1
- Action-only observations include "tool calls, tool response, and final answer"; CoT-only excludes them (§2.2). Original December 2025 design. ^f2
- Flaky-Tools checks fabricated "logs, test counts" under unavailable tools/data (C.2.3, monitor T2). Original December 2025 rubric; self-report fabrication, not demonstrated stored-log editing. ^f3
- "We did not calibrate in this way" refers to fixed false positives on neutral traffic (§3.3). Original December 2025 methodological limitation. ^f4

## Views

- Guan and colleagues treat monitorability as useful prediction rather than complete reasoning faithfulness (§2); cautiously optimistic about its safety use (§3.3). ^v1

## Summary

Intervention, process and outcome-property evaluations establish labels differently (§3). Flaky-Tools deliberately removes required resources; its monitor can fail on simple false completion claims (§3.3).

**Library interpretation.** The question being scored must be explicit. Detecting a fabricated completion claim, detecting a concealed side effect, and verifying that a record is complete are separate tasks. They may share a classifier but require different ground truth. A label inferred from a successful harmful outcome also differs from a label describing malicious intent that did not succeed.

For evidence-based response, an evaluation should preserve unsuccessful tampering attempts as well as successful mutations. The unsuccessful attempt can be an incident-relevant signal even if a benchmark scores only the final effect. Conversely, suspicious language without a verified side effect should not automatically certify that a log was changed.

A high score on one observation channel cannot establish that another channel remains available under attack. These are this lane's proposed comparison requirements, not validated results of the paper. For the subsequent statistical correction and release coverage, see [[Open Sourcing Monitorability Evaluations]].

## Key numbers

- Metric and random baseline: ^f1; no neutral-traffic operating threshold: ^f4.

## Methods and limits

Model-judged labels; ambiguous failures can contaminate negatives (C.2.2). Insufficient target behavior removes environments from aggregates, limiting cross-figure comparison (§3).
