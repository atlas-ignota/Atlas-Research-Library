---
type: source
kind: post
title: "Is a compute crunch coming?"
author: ["Emberson, Luke", "Sevilla, Jaime"]
issued: 2026-05-25
publisher: "Epoch AI, Gradient Updates"
link: "https://epoch.ai/gradient-updates/is-a-compute-crunch-coming"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI inference cost and energy","AI surveillance cost and authoritarian control","Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Is a compute crunch coming?

**Provenance.** Original inference-capacity model, found through Epoch searches. Read setup, prefill/decode formulas, calibration and results. Underlying InferenceX runs were not independently read or reproduced.

**Who is behind it.** Epoch AI researchers; the post explicitly represents authors' views rather than Epoch's institutional position. Funding not checked.

## Facts

- The modeled GB200 NVL72 system has "72 chips" per rack and 13.4 TB HBM (Introducing our setting; Hardware specs). May 2026 model specification. ^f1
- Output rates are "400k", "110k", "9k" tokens/second at respective input lengths 8k, 25k, 128k and 1k output (Calibrating against inference benchmarks, table). May 2026; predictions for Kimi K2.6-like inference, not measured surveillance. ^f2
- Calibration uses "111 runs" of Kimi K2.5 from [SemiAnalysis InferenceX](https://inferencex.semianalysis.com/) (same section). May 2026; repeats underlying experiments, not independently verified here. ^f3

## Views

- Emberson and Sevilla expect demand pressure, with substantial uncertainty (introduction); no confidence interval on rack throughput. ^v1

## Summary

An inference budget depends on context and service constraints as well as model size. This post makes those dependencies explicit rather than estimating runtime from parameter count alone. Its calibration is useful, but moving between models and hardware configurations adds uncertainty. These numbers should be used as scenarios, not as a certified deployment capacity.

**Library calculation and interpretation.** Assume one daily request per person with 1,000 output tokens. For 100 million people, the average output demand is 1.157 million tokens/second. Applying f2 gives 208, 758 or 9,259 GB200 GPUs at the three context lengths, before reserve capacity. Rounding the short-context case to complete racks gives three racks, 216 GPUs. Neither the assumed request nor its output is an empirically validated person profile. No inference tariff is supplied here.

The policy implication is conditional: periodic analysis can use much less compute than assigning an agent to watch each person continuously. That makes the frequency of analysis and the share of people selected for additional processing important variables. Yet the smaller configuration is still a large, memory-rich server system, so a low hardware threshold can cover it even if a training-only rule does not directly limit its inference. The hardware estimate says nothing about obtaining the information or converting an analysis into institutional power.

## Key numbers

- Rates and request lengths: f2; rack size and memory: f1.
- Source equation: weight operations/token = 2 × active parameters (Prefill); attention is additional.

## Methods and limits

Roofline model calibrated on a related model; INT4 weights and FP8 cache. It includes prefill and decode. Closed or stolen frontier weights may differ.
