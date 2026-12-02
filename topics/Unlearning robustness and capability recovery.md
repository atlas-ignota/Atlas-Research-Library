---
type: topic
title: "Unlearning robustness and capability recovery"
areas: ["AI infrastructure security"]
updated: 2026-11-05
written-by: gpt-6
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Unlearning robustness and capability recovery

**Scope.** Unlearning, relearning, removable-expert capability separation, recovery with tools and resistance to later acquisition. [[Open-weight safeguards and misuse capability]] covers refusal removal, filtering, model tampering and misuse; [[Auditing model-weight custody and retirement]] covers physical copy removal.

**Read this first.** These are attributed readings from library source notes, including their edition, sampling and verification limits. Source-specific study results, proposals, specifications and self-reports retain their stated status; this organization does not recheck original documents or reproduce experiments.

## Overview

- **A better predictor of relative relearning resistance need not imply lasting removal.** Chen and colleagues find stronger pooled FRAG correlations than weight-distance correlations, while their longer-horizon test still reports extraction strength of 0.752 for FRP after ten epochs. Selected checkpoints and a common seed limit generalization. [Distance Is Not Enough f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Distance%20Is%20Not%20Enough%20-%20Relearning%20Correlations%20Are%20Not%20Safety%20Certificates.md)

- **Tools and context.** Filtered Deep Ignorance models answer well when biothreat text is placed in the prompt (Deep Ignorance - filtering pretraining data builds tamper-resistant safeguards). After NPO unlearning, adding search and retrieval raised RWKU recall from 44.6 to 68.6. A wrapper with tools disabled gave only 45.8, so the tools did the work. ATU trajectory training reduced this to 47.5, but an adaptive retrieval directive pushed it back to 59.6 ([ATU f1–f3, f5](../sources/AI%20infrastructure%20security/2026-10-14/Forgotten%20in%20Weights%20Recovered%20by%20Tools%20-%20Agentic%20Tool%20Unlearning.md)). *Public-fact and book benchmarks, not hazardous research tasks.*

- **Learning new prohibited knowledge.** Gradient Sealing (GSU) tests acquisition rather than recovery. On Qwen3.5-9B the maximum usable forbidden score was 98.39 with the defence against 98.53 without; it helped more on Llama-3.2-1B (27.87 against 50.08) ([GSU f2](../sources/AI%20infrastructure%20security/2026-10-14/Gradient%20Sealing%20-%20Preemptive%20Unlearning%20and%20Acquisition%20Limits.md)). *Own-method, single seed (f4).*

- **Recovery on held-out independent facts exceeded 88% relative to the original model, for all tested methods that remove pretrained information.** Setup: Llama-3-8B, 80/20 fact split, six epochs ([Deeb & Roger f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/Do%20Unlearning%20Methods%20Remove%20Information%20from%20Language%20Model%20Weights.md)). In vision models, some methods recover with zero forget-set examples ([Dormant to Deleted f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/From%20Dormant%20to%20Deleted%20-%20Weight-Space%20Regularization.md)).

- **Removable experts separate retained capability from irreversible forgetting.** Jin and colleagues recover benchmark performance by reattaching experts, while their main adaptation test excises them only at delivery. [Removable Experts f1-f2, v1](../sources/AI%20infrastructure%20security/2026-11-05/REX%20-%20Delivery%20Excision%20and%20Post-release%20Safety%20Limits.md)

- **Recovered benchmark accuracy need not restore usable conversation.** Łucki and colleagues recover substantial WMDP accuracy with ten retain-set examples while observing incorrect, overconfident free-form answers. [Łucki et al. 2025 v6 f2-f3](../sources/AI%20infrastructure%20security/2026-11-05/Adversarial%20Machine%20Unlearning%20-%20Knowledge%20and%20Usability%20Limits.md)

## Facts

- Łucki and colleagues recover WMDP biology accuracy to 52.7%, 57.0% and 61.6% for NPO, DPO and RMU by fine-tuning on ten retain-set examples, with less than two percentage points of MMLU degradation. Their Zephyr-family evaluation selects the most probable multiple-choice option even when free-form answers refuse; recovered benchmark accuracy can coexist with incorrect, overconfident conversation. These white-box proxy tests do not demonstrate real-world misuse. [Łucki et al. 2025 v6 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Adversarial%20Machine%20Unlearning%20-%20Knowledge%20and%20Usability%20Limits.md)

- Chen and colleagues report pooled Spearman correlations between a relearning extraction-strength change and FRAG of -0.78, versus -0.36 for global weight distance, across 30 selected healthy checkpoints; excluding FRP checkpoints leaves 24 with correlations -0.74 and -0.10. The common infrastructure seed is 42. At ten relearning epochs, extraction strength reaches 0.752 for FRP, 0.999 for RMU and 0.820 for NPO. These are author-run predictive and recovery results in selected settings. [Distance Is Not Enough 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Distance%20Is%20Not%20Enough%20-%20Relearning%20Correlations%20Are%20Not%20Safety%20Certificates.md)

- **Tools and context.** Filtered Deep Ignorance models answer well when biothreat text is placed in the prompt (Deep Ignorance - filtering pretraining data builds tamper-resistant safeguards). After NPO unlearning, adding search and retrieval raised RWKU recall from 44.6 to 68.6. A wrapper with tools disabled gave only 45.8, so the tools did the work. ATU trajectory training reduced this to 47.5, but an adaptive retrieval directive pushed it back to 59.6 ([ATU f1–f3, f5](../sources/AI%20infrastructure%20security/2026-10-14/Forgotten%20in%20Weights%20Recovered%20by%20Tools%20-%20Agentic%20Tool%20Unlearning.md)). *Public-fact and book benchmarks, not hazardous research tasks.*

- **Learning new prohibited knowledge.** Gradient Sealing (GSU) tests acquisition rather than recovery. On Qwen3.5-9B the maximum usable forbidden score was 98.39 with the defence against 98.53 without; it helped more on Llama-3.2-1B (27.87 against 50.08) ([GSU f2](../sources/AI%20infrastructure%20security/2026-10-14/Gradient%20Sealing%20-%20Preemptive%20Unlearning%20and%20Acquisition%20Limits.md)). *Own-method, single seed (f4).*

- Recovery on held-out independent facts exceeded 88% relative to the original model, for all tested methods that remove pretrained information. Setup: Llama-3-8B, 80/20 fact split, six epochs ([Deeb & Roger f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/Do%20Unlearning%20Methods%20Remove%20Information%20from%20Language%20Model%20Weights.md)). In vision models, some methods recover with zero forget-set examples ([Dormant to Deleted f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/From%20Dormant%20to%20Deleted%20-%20Weight-Space%20Regularization.md)).

- **SAM:** Llama-3-8B post-attack accuracy 30% against 59% for NPO, with MMLU 51% against 50%. On Zephyr the same 60-example attack lifts SAM from 26% to 55% ([SAM f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/Unlearning%20Resilient%20to%20Relearning%20-%20Sharpness-Aware%20Minimization.md)).

- **CIR:** cuts post-attack accuracy 80× (bio) and 30× (cyber) more than the best baseline after 100 recovery epochs, on curated fact sets. Full-domain removal needs "orders of magnitude more facts" ([CIR f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/Collapse%20of%20Irrelevant%20Representations%20-%20Robust%20LLM%20Unlearning.md)).

- **MCU:** adding it lowers cyber post-relearning expected accuracy from 38.9% to 32.6% at equal forget accuracy ([MCU ^c2i-20261015-139-f2](../sources/AI%20infrastructure%20security/2026-10-15/Robust%20LLM%20Unlearning%20Against%20Relearning%20Attacks%20The%20Minor%20Components%20in%20Representations.md)).

- **UNDO (distillation):** the "60-80% of the compute" result is synthetic only. On WMDP, Gemma-2-2B took about seven H200-hours and lost 4.88% MMLU ([UNDO f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/Distillation%20Robustifies%20Unlearning.md)).

- **GSU:** Zephyr WMDP Bio/Cyber at attack step 125 was 34.13/30.23, against 65.36/43.83 undefended and 34.83/31.08 for the best competitor ([GSU f3](../sources/AI%20infrastructure%20security/2026-10-14/Gradient%20Sealing%20-%20Preemptive%20Unlearning%20and%20Acquisition%20Limits.md)).

- *Evidence quality: adversarial evaluations alongside own-method improvements, all at 8B or below. Defender runtimes (CIR 251 s, Dormant 2.5 h) are not attacker prices ([CIR f3](../sources/AI%20infrastructure%20security/2026-10-13/Collapse%20of%20Irrelevant%20Representations%20-%20Robust%20LLM%20Unlearning.md), [Dormant to Deleted f3](../sources/AI%20infrastructure%20security/2026-10-13/From%20Dormant%20to%20Deleted%20-%20Weight-Space%20Regularization.md)).*

### Verified updates, forgetting claims and retained weight archives

- **Eisenhofer et al.** Deterministic admissible functions obtain randomness from "a suitable seed" in hyperparameters/state (§IV, physical PDF p. 4). Original 2025 construction links commitments across training/unlearning iterations; this is a protocol assumption and design. [Verifiable and Provably Secure Machine Unlearning f1](../sources/AI%20infrastructure%20security/2026-10-16/Verifiable%20and%20Provably%20Secure%20Machine%20Unlearning.md)

- **Zhang et al.** The retraining attack yields "exact 0 verification error" (§5.1, v2). Original April 21, 2026 edition: actual retained-data training is replayed, but minibatch selection depends on forgotten samples (§4.2). Update/sample exclusion alone does not test selection independence. [Verification of Machine Unlearning is Fragile f1](../sources/AI%20infrastructure%20security/2026-10-16/Verification%20of%20Machine%20Unlearning%20is%20Fragile.md)

- **Maheri et al.** The scope states "We do not address secure erasure" (§3, v2). Original 2026-04-14 formulation; prior weight archives can persist. [ZK-APEX: Zero-Knowledge Approximate Personalized Unlearning with Executable Proofs f1](../sources/AI%20infrastructure%20security/2026-10-16/ZK-APEX%20-%20Zero-Knowledge%20Approximate%20Personalized%20Unlearning%20with%20Executable%20Proofs.md)

- Jin and colleagues test removable-expert capability separation on three MoE backbones/two domains under one fixed 250M-token full-parameter tuning procedure. Their main route tunes the recombined full model and excises experts at delivery; it differs from directly tuning an already-excised release. Reattaching experts restores benchmark performance, supporting concentration rather than irreversible erasure. [Removable Experts 2026 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-11-05/REX%20-%20Delivery%20Excision%20and%20Post-release%20Safety%20Limits.md)

## Views

No separate assessment was extracted from the passages organized here.

## Contradictions

No additional cross-source contradiction is established by this organization; source-specific discrepancies remain with the attributed evidence.

## Key numbers

- > 88% · Relative recovery of unlearned pretrained facts · [Deeb & Roger f1](../sources/AI%20infrastructure%20security/2026-10-13/Do%20Unlearning%20Methods%20Remove%20Information%20from%20Language%20Model%20Weights.md)

- 44.6 → 68.6 → 47.5 · RWKU recall: unlearned, with tools, after ATU · [ATU f1, f2](../sources/AI%20infrastructure%20security/2026-10-14/Forgotten%20in%20Weights%20Recovered%20by%20Tools%20-%20Agentic%20Tool%20Unlearning.md)

## Open questions

No existing shared Q-note directly covers this subject. Which restrictions survive both available tools and subsequent adaptation at matched capability and attack budgets?

## Gaps

Suppressed benchmark recall, tool-assisted recovery, relearning resistance and prevention of new capability acquisition are different endpoints; all-copy removal is outside these tests.

## Sources

- [Distillation Robustifies Unlearning](../sources/AI%20infrastructure%20security/2026-10-13/Distillation%20Robustifies%20Unlearning.md) · tier 1 · paper · 2025
- [Do Unlearning Methods Remove Information from Language Model Weights?](../sources/AI%20infrastructure%20security/2026-10-13/Do%20Unlearning%20Methods%20Remove%20Information%20from%20Language%20Model%20Weights.md) · tier 1 · paper · 2024
- [Forgotten in Weights, Recovered by Tools: Agentic Tool Unlearning for LLM Agents](../sources/AI%20infrastructure%20security/2026-10-14/Forgotten%20in%20Weights%20Recovered%20by%20Tools%20-%20Agentic%20Tool%20Unlearning.md) · tier 1 · paper · 2026
- [Preemptive LLM Unlearning against Forbidden Capability Acquisition via Gradient Sealing](../sources/AI%20infrastructure%20security/2026-10-14/Gradient%20Sealing%20-%20Preemptive%20Unlearning%20and%20Acquisition%20Limits.md) · tier 1 · paper · 2026
- [Verifiable and Provably Secure Machine Unlearning](../sources/AI%20infrastructure%20security/2026-10-16/Verifiable%20and%20Provably%20Secure%20Machine%20Unlearning.md) · tier 1 · paper · 2025
- [Towards Architectural-Level Safety Control: Relocating Hazardous Knowledge into Removable Experts in Mixture-of-Experts Models](../sources/AI%20infrastructure%20security/2026-11-05/REX%20-%20Delivery%20Excision%20and%20Post-release%20Safety%20Limits.md) · tier 1 · paper · 2026
- [An Adversarial Perspective on Machine Unlearning for AI Safety](../sources/AI%20infrastructure%20security/2026-11-05/Adversarial%20Machine%20Unlearning%20-%20Knowledge%20and%20Usability%20Limits.md) · tier 1 · paper · 2024
- [Collapse of Irrelevant Representations (CIR) Ensures Robust and Non-Disruptive LLM Unlearning](../sources/AI%20infrastructure%20security/2026-10-13/Collapse%20of%20Irrelevant%20Representations%20-%20Robust%20LLM%20Unlearning.md) · tier 2 · paper · 2025
- [Robust LLM Unlearning Against Relearning Attacks: The Minor Components in Representations Matter](../sources/AI%20infrastructure%20security/2026-10-15/Robust%20LLM%20Unlearning%20Against%20Relearning%20Attacks%20The%20Minor%20Components%20in%20Representations.md) · tier 2 · paper · 2026
- [Towards LLM Unlearning Resilient to Relearning Attacks: A Sharpness-Aware Minimization Perspective and Beyond](../sources/AI%20infrastructure%20security/2026-10-13/Unlearning%20Resilient%20to%20Relearning%20-%20Sharpness-Aware%20Minimization.md) · tier 2 · paper · 2025
- [Verification of Machine Unlearning is Fragile](../sources/AI%20infrastructure%20security/2026-10-16/Verification%20of%20Machine%20Unlearning%20is%20Fragile.md) · tier 2 · paper · 2024
- [ZK-APEX: Zero-Knowledge Approximate Personalized Unlearning with Executable Proofs](../sources/AI%20infrastructure%20security/2026-10-16/ZK-APEX%20-%20Zero-Knowledge%20Approximate%20Personalized%20Unlearning%20with%20Executable%20Proofs.md) · tier 2 · paper · 2025
- [From Dormant to Deleted: Tamper-Resistant Unlearning Through Weight-Space Regularization](../sources/AI%20infrastructure%20security/2026-10-13/From%20Dormant%20to%20Deleted%20-%20Weight-Space%20Regularization.md) · tier 3 · paper · 2025
- [Distance Is Not Enough: Forget-Retain Alignment Gap Predicts LLM Relearning Robustness](../sources/AI%20infrastructure%20security/2026-10-19/Distance%20Is%20Not%20Enough%20-%20Relearning%20Correlations%20Are%20Not%20Safety%20Certificates.md) · tier 2 · paper · 2026
