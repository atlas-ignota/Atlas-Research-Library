---
type: source
kind: paper
title: "QScheduler: Adaptive Gradient Sampling for Zeroth-Order On-Device Training on INT8 NPUs"
author: ["Amaral, Victor Felipe Domingues Do", "Demaj, Pierre", "Libessart, Erwan", "Folliot, Laurent", "Kolar, Anthony", "Bénabès, Philippe"]
issued: 2026-07-21
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.18802"
arxiv: "2607.18802"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# QScheduler: Adaptive Gradient Sampling for Zeroth-Order On-Device Training on INT8 NPUs

**Provenance.** Read arXiv v1 HTML §§III–VII, Figures 2/4 and Tables III–IV; found through inference-accelerator training searches. Bibliography helper matched. No full-text reproduction: the article's IEEE notice requires permission for redistribution, saying "Permission from IEEE must be obtained".

**Who is behind it.** STMicroelectronics and GeePs/CNRS/university researchers; the hardware vendor participates in evaluating its platform. Primary preprint, not independently reproduced.

## Facts

- In the CPU/NPU split, "The NPU executes only forward passes" while the CPU estimates gradients and updates weights (Figure 2). As of July 2026; original method/hardware implementation. ^f1
- Trainable parameters are "copied from flash to PSRAM" (§III-D), providing writable storage. Original implementation; this does not attack authenticated or immutable weights. ^f2
- The physical STM32N6 demonstration uses MobileNetV2 and "2000 images stored in Flash" from STL-10 (§IV-B, Figure 4). As of July 2026; original hardware convergence demonstration, distinct from simulated EuroSAT results. ^f3

## Views

- Amaral and colleagues propose adapting the number of sampled perturbations to reduce wasted forward evaluations while preserving convergence (§III-A). No numerical confidence; hardware runtime and energy profiling remain future work (§VII). ^v1

## Summary

This is a concrete INT8 inference-NPU training example, but only its final classification layer is trained. The Cortex-M55 CPU maintains optimization state in external memory. Quantization-aware perturbations change INT8 parameters by one representable step; smaller changes could vanish.

## Key numbers

- Simulated ResNet18 EuroSAT: 86.21±0.20% for QScheduler versus 90.48±0.36% floating point, maximum sampling count 1024 (Table III).
- Those accuracy values are simulation, not measurements from the physical 2,000-image STL-10 run (^f3).

## Methods and limits

Pretrained backbones, floating-point preparation/calibration, head-only adaptation. Sampling count increases forward evaluations; no measured hardware time, energy or frontier-scale efficiency is supplied. The writable PSRAM assumption is essential.

**Library inference.** INT8 arithmetic and absence of backward support do not certify negligible training ability when writable parameters remain. This result supplies neither a physical bypass nor a residual-training factor for a genuinely frozen chip.
