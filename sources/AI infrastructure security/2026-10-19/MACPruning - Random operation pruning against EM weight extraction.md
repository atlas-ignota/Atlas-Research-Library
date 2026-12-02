---
type: "source"
kind: "paper"
title: "MACPruning: Dynamic Operation Pruning to Mitigate Side-Channel DNN Model Extraction"
author: ["Ding, Ruyi","Gongye, Cheng","Ranney, Davis","Ding, Aidong Adam","Fei, Yunsi"]
issued: "2025-02-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.15020"
arxiv: "2502.15020"
license: "https://arxiv.org/licenses/nonexclusive-distrib/1.0/"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MACPruning: Dynamic Operation Pruning to Mitigate Side-Channel DNN Model Extraction

**Provenance.** Primary defense paper, found by tracing commercial-accelerator side-channel research and its follow-ups. Read arXiv v1, especially §§III–VI; the submission page says accepted at HOST 2025. The arXiv distribution license is not an open third-party reuse grant. One work; a later bypass is [[Double Strike - Testing the MACPruning defense]].

**Who is behind it.** Northeastern University researchers evaluating their own countermeasure. Their efficiency and security claims rely on an attack model and signal-to-noise calculation, alongside physical experiments, rather than a general proof covering arbitrary preprocessing.

## Facts

- The physical experiment uses an "ARM Cortex-M4 STM32F417IG" with near-field EM acquisition at 5 GS/s (§V-A1, PDF p.7). As of February 20, 2025; original setup. The target is a microcontroller with DSP/FPU instructions, not a dedicated TPU or data-centre GPU. ^f1
- MACPruning randomly skips operations associated with input pixels; its importance-aware variant always retains selected important pixels. Its reported low cost is "less than 3%" (contributions, PDF p.2). As of publication; original defense claim, scoped to tested/configured image models and execution analysis, not universal overhead. ^f2
- The empirical mitigation-strength plot averages 20 measurements, each using "100,000 EM traces" (§V-C, PDF p.8). As of publication; original experiment. The plotted quantity is the inferred trace-count multiplier from measured leakage/SNR, not an end-to-end failed extraction campaign of that multiplied size. ^f3
- Accuracy degradation is measured as "relative accuracy drop" (§V-D, PDF p.8): the original-minus-protected accuracy divided by original accuracy. As of publication; original metric definition. These percentages should not be reported as percentage-point losses. ^f4
- Under its aligned cumulative-leakage analysis, the paper says "only the first 5 weights remain vulnerable" for random pixel activation probability 0.5 (§III-E, PDF p.5). As of publication; original model-dependent inference, using a trace-multiplier cutoff of 1,000. This is not an unconditional security bound against trace realignment. ^f5

## Views

- Ding and colleagues argue that input redundancy enables random omission with a better cost/utility tradeoff than conventional masking or shuffling. Their importance-aware mask aims to preserve classification-critical information while spreading leakage from other operations over time (§§III–V). No confidence intervals are supplied for a deployment-level guarantee. ^v1
- §VI considers an adaptive attacker combining leakage information under its specified model; it does not experimentally cover the control-flow pattern classification and realignment subsequently studied by Double Strike. This comparison is an inference from the two read methods, not an additional claim made by MACPruning's authors. ^v2

## Summary

MACPruning is an evaluated software defense against differential EM weight extraction on an embedded processor. It changes the sequence of multiply-accumulate operations by randomly omitting input pixels. Its importance-aware variant first learns which input positions should always be preserved, then randomizes less important ones. This attempts to retain task accuracy while depriving a conventional correlation attack of both stable timing and a predictable accumulation history.

The experiments physically measure EM leakage on a Cortex-M4 and compare signal-to-noise ratios against a derived trace-count multiplier. Each empirical measurement uses 100,000 traces, with averages over 20 measurements. That supports the stated leakage model; it does not directly measure the success of every possible recovery method or execute the exponentially larger acquisition campaigns inferred by the formula. Accuracy and overhead studies use image classifiers, and the loss metric is relative accuracy degradation.

The protection model is conditional on how the attacker aligns and exploits the traces. The authors analyze an adaptive leakage-combination scenario, but a later study identifies observable execution/skip paths that permit preprocessing before correlation. Read this work alongside Double Strike: the latter evaluates its own reconstructed implementation because the original implementation was not released. Neither paper demonstrates protection or bypass on data-centre accelerators. The defense remains useful as a concrete, measured example of trading computation and inference utility for leakage reduction, with the attacker's preprocessing capabilities made explicit.

## Key numbers

- 20 measurements of 100,000 EM traces each for empirical mitigation-strength estimates (§V-C, PDF p.8).
- Claimed overhead below 3% (PDF p.2); per-model Table III uses configured pixel-activation probabilities, not a universal guarantee.
- Trace-count multiplier 1,000 is the authors' successful-defense cutoff (§IV, PDF p.6), not a proven infeasibility threshold.

## Methods and limits

Known implementation, chosen inputs, microcontroller EM; image-classification utility tests. Analytic/SNR-based extraction cost, not a full adaptive recovery benchmark. The following source is necessary context: [[Double Strike - Testing the MACPruning defense]].
