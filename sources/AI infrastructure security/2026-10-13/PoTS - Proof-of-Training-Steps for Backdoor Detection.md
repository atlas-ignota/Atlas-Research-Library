---
type: source
kind: paper
title: "PoTS: Proof-of-Training-Steps for Backdoor Detection in Large Language Models"
author: ["Seddik, Issam", "Souihi, Sami", "Tamaazousti, Mohamed", "Piergiovanni, Sara Tucci"]
issued: 2025-10-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.15106"
doi: "10.48550/arXiv.2510.15106"
arxiv: "2510.15106"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance", "Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
csl-type: preprint
status: unreviewed
standing: noncanonical
---

# PoTS: Proof-of-Training-Steps for Backdoor Detection in Large Language Models

**Provenance.** Read v1 PDF with a parallel reader after following insider-training-audit leads. The 2026-10-13 full-text pass downloaded and checked the same ten-page edition and ran the bibliography helper.

**Who is behind it.** Paris-Saclay/CEA LIST researchers; computational work used the CEA List FactoryIA supercomputer with Île-de-France Regional Council support (§7, p.9). The paper proposes and evaluates its authors' own protocol. Bibliography helper verified the arXiv record and returned `retracted: false` on 2026-10-13.

## Facts
- Experiments use "0.5B-1.5B parameters" (§4.1, p.6). As of October 2025; original experiment. ^f1
- LM-head-only detection needs about 50% poisoning for Llama, versus roughly 10% for most others (§4.2); authors call the method a "lightweight, heuristic alternative" (§3, p.4). Same as-of; original results and method designation. ^f2
- The reported speed advantage is workload-specific: verification is "sometimes 3× faster", specifically for Falcon 3-1B (§4.2, p.8, Figure 4). As of October 2025; original experiment, not a universal speed guarantee. ^f3
- The same-hardware assumption is explicit: "assumes identical hardware configurations between trainer and auditor" (§5, p.9). As of October 2025; original method limitation. ^f4

## Views
- Authors advocate independent checks during training to reveal undisclosed poisoned batches or additional updates, particularly insider attacks (Abstract). ^v1

## Summary
A supervisor checks a trainer's declared update by starting from the previous checkpoint, replaying the declared batch while freezing early layers, and comparing the selected late-layer weights. A threshold calibrated from honest replay is intended to tolerate natural numerical variability while flagging poisoned batches or undisclosed additional steps. Checking each update can expose a deviation when it occurs; the paper's endpoint is training-recipe accountability and early warning, rather than a cryptographic certificate that the resulting model has no harmful behavior.

The experiments cover small instruction-tuned Llama, Falcon and Qwen models, targeted refusal and jailbreaking attacks, and concealed extra poisoned steps. Sensitivity depends on model and verifier coverage. The language-model head alone responds at about 10% batch poisoning for most tested models, whereas Llama requires around 50%; including additional posterior layers improves sensitivity. The reported speed advantage reaches approximately threefold in the Falcon example, with broader cost and detection trade-offs illustrated in Figures 3–4. The authors also find degradation when verification spans longer sequences of updates with earlier layers frozen.

This is a concrete proposal for checking insider deviations during training, with several boundaries to preserve. The method relies on shared starting weights, declared recipe details and matching hardware. Its evaluation does not establish frontier-scale pretraining, reinforcement-learning compatibility, arbitrary adaptive-attack resistance, or certification of benign approved data. A malicious recipe faithfully executed remains outside what a recipe-conformance check can establish. The paper itself describes the lightweight method as heuristic.

## Key numbers
- Model range 0.5–1.5B (f1); poisoning thresholds about 50%/10% (f2).
- Up to about 3× faster verification in the Falcon example (Figure 4 and §4.2, p.8; f3).

## Methods and limits
Assumes identical trainer/auditor hardware (f4); limited LoRA compatibility (§5, p.9). Longer sequences weaken detection (Figure 6). Setup calls one Qwen variant 1B while Table 1/Figure 3 label it 1.5B; no frontier-pretraining result established. These are experiments with selected attacks, not a completeness proof against all deviations. PDF extraction flattens formulas and Table 1; consult the linked PDF for mathematical or cell-level use.
