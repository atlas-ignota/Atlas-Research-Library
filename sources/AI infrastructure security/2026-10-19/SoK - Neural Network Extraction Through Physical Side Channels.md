---
type: source
kind: paper
title: "SoK: Neural Network Extraction Through Physical Side Channels"
author: ["Horváth, Péter", "Lauret, Dirk", "Liu, Zhuoran", "Batina, Lejla"]
issued: 2024
publisher: "33rd USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/horvath"
doi: "10.5555/3698900.3699091"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: unknown
status: unreviewed
standing: noncanonical
---

# SoK: Neural Network Extraction Through Physical Side Channels

**Provenance.** Primary systematization paper, pp.3403–3422, found through a physical-extraction bibliography maintained by its author. Read the introduction, parameter-extraction analysis §§6.1–6.3, input-recovery distinction §7 and outlook §8 in the [USENIX PDF](https://www.usenix.org/system/files/usenixsecurity24-horvath.pdf). The authors' [PROACT publication list](https://project-proact.nl/publications/) supplies the indexing identifier above; the initial bib attempt returned HTTP 404 from doi.org; the page-derived identity was rechecked in the dated pass below. Byline, title, venue and year were checked on the paper and proceedings page.

**Who is behind it.** Radboud University hardware-security researchers, including authors of other extraction demonstrations. This is a critical synthesis plus limited original analysis/simulation/experiments. The surveyed attacks are not independent replications; its simulated parameter perturbations are not measured recovery of a whole model.

## Facts

- The review identifies a common parameter-extraction prerequisite: "exact inputs and the architecture" (§6.1.3, p.3412). As of August 2024; synthesis of earlier attacks, including [[CSI NN - Microcontroller EM architecture and weight recovery]] and [[MaskedNet - FPGA masking defense and higher-order limits]]. Individual papers can require still stronger input control or implementation knowledge. ^f1
- Its own error-sensitivity experiment adds "noises from Gaussian distributions" to trained model parameters (§6.2.1, p.3413). As of publication; original simulation using CIFAR-10 classifiers. This tests sensitivity to an assumed extraction-error model, not observed noise in an end-to-end large-model extraction campaign. ^f2
- The authors warn that many numerical-recovery demonstrations consider one small kernel, "recovering 9 weights" (§6.2.2, p.3413). As of publication; literature assessment, not a new count of successfully stolen production models. The related original systolic-array experiment is [[Systolic-array model extraction through correlation power analysis]]. ^f3

## Views

- Horváth and colleagues argue that error propagation and acquisition/analysis complexity obstruct the leap from first-layer recovery to a functional complete model (§6.2–6.3). Their Gaussian perturbation study illustrates model-dependent sensitivity; it is not a universal impossibility bound. ^v1
- The review distinguishes architecture, numerical parameters and inputs, and recommends more explicit attack assumptions and work on architectures beyond MLP/CNN/BNN (§8). It discusses masking, shuffling and desynchronization with speed/area costs, citing earlier work rather than newly validating every defense. ^v2

## Summary

This systematization is useful for reading physical extraction claims consistently. It decomposes the attack objective and stages, then asks what the observer must know, control and measure for each. Architecture inference, parameter recovery and recovery of inference inputs have different requirements and should not be counted as equivalent demonstrations.

The parameter section critically examines a common extrapolation: recovering selected first-layer parameters does not establish that a complete useful network can be reconstructed. Errors in recovered parameters affect later intermediate-value hypotheses. The authors simulate parameter perturbations in image classifiers to show that even high parameter correlation can coexist with substantial task degradation, and that sensitivity depends on architecture. Those experiments depend on a Gaussian error model; they do not substitute for an end-to-end physical extraction experiment or bound every adaptive recovery algorithm.

The complexity discussion separates acquisition from statistical analysis. Larger models require capturing more operations and testing many candidate parameter values. Small-kernel demonstrations therefore leave significant scale questions open even when the underlying leakage mechanism is real. The review's outlook notes limited coverage of transformers and other newer architecture families as of its 2024 publication. Its defense discussion is a citation guide to earlier masking, shuffling and desynchronization studies. Later TPUXtract, final BarraCUDA, ModelSpy and Double Strike results should be read separately rather than assumed covered by this earlier review.

## Key numbers

- Nine weights in the illustrative small-kernel scope warning (§6.2.2, p.3413); not a frontier-model extraction scale.

## Methods and limits

Literature taxonomy and conditional scaling/error analysis; parameter-noise simulation, not measured full-network recovery. The paper's separate attribute/input-recovery experiment is not evidence for numerical-weight extraction. Bibliographic identifier remains unresolved after the mandated helper call.

## 2026-10-19 — codex-2 — gpt-6 — Bibliographic identity check

The required helper again returned HTTP 404 for `10.5555/3698900.3699091`. Checked the [USENIX presentation page](https://www.usenix.org/conference/usenixsecurity24/presentation/horvath) and the [publisher PDF cover](https://www.usenix.org/system/files/usenixsecurity24-horvath.pdf), physical PDF p. 1: title, four-author byline and 33rd USENIX Security Symposium, 14–16 August 2024, agree with the existing identity. Retained the publisher-derived fields and changed `bib: pending` to `bib: page`. The supplied indexing identifier is unresolved; no successful retraction check occurred, so `retracted: unknown` replaces the unsupported false value. This is a metadata check, not a new reading of the analysis. ^ft-c2-20261019-sok-bib
