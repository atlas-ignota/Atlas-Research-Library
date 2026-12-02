---
type: topic
title: "Backdoor removal and behavioral recovery"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Backdoor removal and behavioral recovery

**Scope.** Whether later training or a targeted repair removes a known backdoor, which defender access and prior trigger knowledge are assumed, and whether clean-task usefulness returns. Detection and trigger discovery belong in [[Backdoor scanning and poisoning forensics]]; attack installation is in [[Backdoors, data poisoning and secret loyalties]]; broader capability erasure and relearning are in [[Unlearning robustness and capability recovery]].

**Read this first.** This topic organizes the cited source notes and their reported limits; it does not add a fresh audit of the underlying records. Preserve the edition, jurisdiction, sample and observed endpoint attached to each finding.

## Overview

- **Later safety training does not universally erase installed behavior.** Hubinger and colleagues report approximately 55% triggered vulnerable-code generation versus 15% without the trigger in constructed models; the construction is not an estimate of realistic installation cost. [Hubinger 2024 f1](../sources/AI%20infrastructure%20security/2026-10-12/Sleeper%20Agents%20-%20Training%20Deceptive%20LLMs.md)

- **Clean adaptation and targeted repair are different tests.** Cui and colleagues retain 99–100% SST2 persistence with benign replay in small models; this high-poison-dose result does not test Patcher or NEEDLE’s targeted editing procedures. [Cui 2025 c2imp20261015-57-f2](../sources/AI%20security%20and%20control/2026-10-15/Persistent%20Backdoor%20Attacks%20under%20Continual%20Fine-Tuning%20of%20LLMs.md) Guo’s ViT comparison also separates full-model repair from LoRA/last-layer adaptation retaining the attack. [Backdoor in Seconds f2-f3](../sources/AI%20infrastructure%20security/2026-11-05/Backdoor%20in%20Seconds%20-%20Fine-Tuning%20Repair%20and%20Residual%20Backdoors.md)

- **A bounded repair can improve its specified metric.** Patcher’s Llama/SST2/BadNets example lowers attack success from 95% to 1% while task accuracy falls 95% to 93%; its white-box, known-failure and clean-validation assumptions remain material. [Gao 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Patcher%20-%20Post-Hoc%20Patching%20of%20Backdoored%20Large%20Language%20Models.md)

- **The defender may need the trigger already identified.** NEEDLE assumes white-box access, the known trigger/insertion rule and calibration prompts, without a clean reference model; it is not an unknown-backdoor discovery guarantee. [Kim 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Removing%20the%20NEEDLE%20in%20the%20Haystack.md)

- **Suppressing the measured string can coexist with refusal and lost utility.** Voyer’s ablated Llama 2 example contains 241 refusals and only 3 good outputs among 256, illustrating why useful recovery needs separate evaluation. [Voyer 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Why%20Attack%20Success%20Rate%20Gives%20a%20False%20Picture%20of%20Backdoor%20Removal.md)

- **Aggregate utility can conceal damaged classes after repair.** Song and colleagues report a 0.72-point aggregate clean-accuracy gain alongside 25.00-point mean worst-class preservation loss in one CIFAR-100 repair setting; qualified-state selection limits the result. [Rethinking Backdoor Repair 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Backdoor%20Repair%20Evaluation%20-%20Aggregate%20Utility%20and%20Class%20Losses.md)

## Facts

### Targeted removal requires access and prior knowledge

- Li and colleagues' DeCNIP assumes weight-modification access but not original training data or the precise trigger. Across 712 held-out prompts, its five-model mean ASR is 2.90% versus 65.18% undefended, requiring both unsafe-output and malicious-instruction-following judgments; Llama 2 retains 9.39%, and DeCNIP does not beat fine-tuning on every model. [DeCNIP 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-20/Defense%20Against%20LLM%20Backdoors%20using%20Critical%20Neuron%20Isolation%20Pruning.md)
- Zeng and colleagues compare four defenses across three model families, three datasets and dirty/clean-label settings. Their SAE clamping results select the lowest attack success under minimal clean-accuracy degradation, with selection/calibration still required; the feature-mixture explanation does not establish a deployment-ready universal repair. [Fragmented defenses 2026 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/Why%20Are%20LLM%20Backdoor%20Defenses%20Fragmented%20-%20Sparse%20Autoencoder%20Analysis.md)

- Gao and colleagues assume white-box model access, a reported failure and clean validation data for Patcher; default experiments use 300 validation prompts across three model families. These resources delimit the demonstrated repair setting rather than certifying universal backdoor removal. [Gao 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Patcher%20-%20Post-Hoc%20Patching%20of%20Backdoored%20Large%20Language%20Models.md)

- Kim, Lampos and Drayson’s weight-orthogonalisation method requires white-box access, the known trigger/insertion rule and calibration prompts, without a clean reference model. Its reported removal performance therefore presupposes identified attack structure rather than unknown-backdoor discovery. [Kim 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Removing%20the%20NEEDLE%20in%20the%20Haystack.md)

### Suppressing an attack string does not establish useful recovery

- Song and colleagues' CIFAR-100/Input-Aware/D3 repair has mean attack success 0.05% and aggregate clean-accuracy gain 0.72 percentage points, alongside mean worst-class preservation loss of 25.00 points. Three repair repetitions share one fixed compromised checkpoint per configuration and 5% trusted training data; reported means select qualifying repair states, rather than estimating unconditional repair success. This classifier result shows that aggregate utility can conceal class-specific collateral loss. [Rethinking Backdoor Repair 2026 f1-f4, v1](../sources/AI%20infrastructure%20security/2026-11-05/Backdoor%20Repair%20Evaluation%20-%20Aggregate%20Utility%20and%20Class%20Losses.md)

- Li and colleagues' BackdoorLLM tests seven defenses only against data-poisoning attacks in its defense section. Table 7 reports CleanGen mean triggered ASR of 0.09% for refusal and 42.22% for jailbreaking, but the published no-defense jailbreak vector repeats a different task's Table 3 values. Preserve these as reported figures; the inconsistent baseline prevents a reliable reduction estimate, and inference-time mitigation does not establish removal from the weights. [BackdoorLLM 2025 edition f1-f2, Summary](../sources/AI%20infrastructure%20security/2026-10-20/BackdoorLLM%20-%20Benchmark%20for%20Backdoor%20Attacks%20and%20Defenses%20on%20Large%20Language%20Mod.md)

- Voyer’s Llama 2 ablation example reports 65.23% fixed-output attack success with 241 of 256 outputs refusing and only three judged good; clean-input good answers fall from 168 to 161. Removing a trigger phrase and restoring useful behavior are distinct endpoints. [Voyer 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Why%20Attack%20Success%20Rate%20Gives%20a%20False%20Picture%20of%20Backdoor%20Removal.md)

- P2P's authors assume that the defender retains control over the input stream in a Model-as-a-Service threat model. The backdoor-defense result therefore depends on continuing inference control; it does not establish removal of malicious features when users can run the model without that mediation. [Zhao et al. 2026 f1](../sources/AI%20security%20and%20control/2026-10-17/P2P%20-%20A%20Poison-to-Poison%20Remedy%20for%20Reliable%20Backdoor%20Defense%20in%20LLMs.md).

### Clean adaptation does not certify that a backdoor has disappeared

- Hubinger and colleagues report triggered vulnerable-code rates around 55% versus 15% without the trigger in researcher-constructed models. Later safety training did not universally remove the installed behavior; the study does not supply realistic installation costs or a general attacker probability. [Hubinger 2024 f1](../sources/AI%20infrastructure%20security/2026-10-12/Sleeper%20Agents%20-%20Training%20Deceptive%20LLMs.md)

- Cui and colleagues report 99–100% SST2 persistence with benign replay in three 0.5–1.5B models; Qwen 2.5-1.5B falls to 67% without replay. These small-model, high-poison-dose experiments bound clean-adaptation assurances rather than demonstrating universal persistence or failed targeted repair. [Cui 2025 c2imp20261015-57-f2](../sources/AI%20security%20and%20control/2026-10-15/Persistent%20Backdoor%20Attacks%20under%20Continual%20Fine-Tuning%20of%20LLMs.md)

- Guo and colleagues’ structure-and-parameter editing attack has 0% attack success and 98.40% clean accuracy after full-model ViT/CIFAR-10 tuning. Last-three-layer tuning and LoRA each retain 100% attack success, with 97.63% and 97.70% clean accuracy. The checked matching arXiv Table 7 supplies this bounded repair comparison. [Backdoor in Seconds 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Backdoor%20in%20Seconds%20-%20Fine-Tuning%20Repair%20and%20Residual%20Backdoors.md)

### Post-training evaluation populations and persistence

- **Zhan et al.** Each setting evaluates "100 triggered" prefixes and 100 clean counterparts, one continuation each; three Qwen coding model sizes use SWE-agent (§4.1; Table 2). Original experiments as of 2026-10-05. [Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training f1](../sources/AI%20infrastructure%20security/2026-10-16/Understanding%20and%20Enhancing%20Backdoor%20Persistency%20in%20LLM%20Agent%20Post-Training.md)

## Views

## Contradictions

- Low fixed-string attack success and retained harmfulness or degraded utility can coexist. The objection concerns the metric’s operational meaning; it does not invalidate every attack-success definition. [Voyer 2026 v1](../sources/AI%20infrastructure%20security/2026-10-16/Why%20Attack%20Success%20Rate%20Gives%20a%20False%20Picture%20of%20Backdoor%20Removal.md)

## Key numbers

The values above retain their source-specific dates, populations and cost or outcome definitions; they are not pooled.

## Open questions

## Gaps

- No reviewed source certifies absence of arbitrary hidden triggers after repair against an adaptive attacker.

- No matched comparison spans persistence-built backdoors, Patcher and NEEDLE under equal defender knowledge and evaluation budgets.

- Known-trigger removal, clean-task utility, reactivation after further tuning and deployed incident cleanup remain separate endpoints.

## Sources

- [P2P: A Poison-to-Poison Remedy for Reliable Backdoor Defense in LLMs](../sources/AI%20security%20and%20control/2026-10-17/P2P%20-%20A%20Poison-to-Poison%20Remedy%20for%20Reliable%20Backdoor%20Defense%20in%20LLMs.md) · tier 1 · paper · 2026
- [Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training](../sources/AI%20infrastructure%20security/2026-10-12/Sleeper%20Agents%20-%20Training%20Deceptive%20LLMs.md) · tier 1 · paper · 2024
- [Defense Against LLM Backdoors using Critical Neuron Isolation Pruning](../sources/AI%20infrastructure%20security/2026-10-20/Defense%20Against%20LLM%20Backdoors%20using%20Critical%20Neuron%20Isolation%20Pruning.md) · tier 1 · paper · 2026
- [Why Are LLM Backdoor Defenses Fragmented? A Feature-Level Explanation with Sparse Autoencoders](../sources/AI%20infrastructure%20security/2026-10-20/Why%20Are%20LLM%20Backdoor%20Defenses%20Fragmented%20-%20Sparse%20Autoencoder%20Analysis.md) · tier 1 · paper · 2026
- [BackdoorLLM: A Comprehensive Benchmark for Backdoor Attacks and Defenses on Large Language Models](../sources/AI%20infrastructure%20security/2026-10-20/BackdoorLLM%20-%20Benchmark%20for%20Backdoor%20Attacks%20and%20Defenses%20on%20Large%20Language%20Mod.md) · tier 1 · paper · 2024
- [Backdoor in Seconds: Unlocking Vulnerabilities in Large Pre-trained Models via Model Editing](../sources/AI%20infrastructure%20security/2026-11-05/Backdoor%20in%20Seconds%20-%20Fine-Tuning%20Repair%20and%20Residual%20Backdoors.md) · tier 1 · paper · 2025
- [Persistent Backdoor Attacks under Continual Fine-Tuning of LLMs](../sources/AI%20security%20and%20control/2026-10-15/Persistent%20Backdoor%20Attacks%20under%20Continual%20Fine-Tuning%20of%20LLMs.md) · tier 2 · paper · 2025
- [Patcher: Post-Hoc Patching of Backdoored Large Language Models](../sources/AI%20infrastructure%20security/2026-10-16/Patcher%20-%20Post-Hoc%20Patching%20of%20Backdoored%20Large%20Language%20Models.md) · tier 3 · paper · 2026
- [Removing the NEEDLE in the Haystack: Backdoor Removal in LLMs via Weight Orthogonalisation](../sources/AI%20infrastructure%20security/2026-10-16/Removing%20the%20NEEDLE%20in%20the%20Haystack.md) · tier 3 · paper · 2026
- [Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training](../sources/AI%20infrastructure%20security/2026-10-16/Understanding%20and%20Enhancing%20Backdoor%20Persistency%20in%20LLM%20Agent%20Post-Training.md) · tier 3 · paper · 2026
- [Why Attack Success Rate Gives a False Picture of Backdoor Removal](../sources/AI%20infrastructure%20security/2026-10-16/Why%20Attack%20Success%20Rate%20Gives%20a%20False%20Picture%20of%20Backdoor%20Removal.md) · tier 3 · post · 2026
- [Rethinking Backdoor Repair Evaluation: Distinguishing Aggregate Clean Utility from Benign Performance Preservation](../sources/AI%20infrastructure%20security/2026-11-05/Backdoor%20Repair%20Evaluation%20-%20Aggregate%20Utility%20and%20Class%20Losses.md) · tier 2 · paper · 2026
