---
type: topic
title: "Post-training scaling and capability elicitation"
areas: ["AI capabilities and trajectory"]
updated: 2026-10-17
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Post-training scaling and capability elicitation

**Scope.** How RL compute, initialization, small weight updates, inference and system integration change measured capability; what an evaluation can say about the remaining capability gap. [[Algorithmic efficiency and compute scale]] covers pretraining history; [[AI progress measurement and forecasting]] covers operational transfer; [[Benchmark integrity, grading and contamination]] covers test validity and contamination. Governance implications connect to [[Cloud-provider safeguards and enforcement coverage]].

**Read this first.** Compute-response curves are not annual rates of methodological improvement. Much of the evidence comes from developers evaluating their own recipes or model family, and from math or chess rather than autonomous work. This topic preserves the imported records' checked facts separately from their broader retained interpretations.

## Overview

- **RL performance can be forecast over a limited extension within one distribution.** ScaleRL fits 1,000 held-out prompts and tests an 8B run from 50,000 to 100,000 GB200 GPU-hours. This supports one doubling, not unbounded growth or a general agent capability ceiling. [ScaleRL f1–f3, f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md)
- **Small-budget recipe rankings can reverse, and initialization matters.** ScaleRL finds different asymptotes and a larger model using one-sixth of the smaller model's RL compute to exceed its performance. Chess experiments relate local RL improvement to log pretraining tokens. [ScaleRL f4–f6](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md), [Shen f1–f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md)
- **RL's effect depends on task difficulty and the success metric.** Chess RL improves pass@1 more than pass@16 and can surface rare correct moves while reinforcing wrong ones. Ring-Zero's claims about discovery and prerequisite scale are developer interpretations from two models. [Shen f4–f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md), [Ring-Zero f1, f6, v1–v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md)
- **A small adaptation can recover substantial tested performance without establishing an exhaustive ceiling.** Fewer than 100 trainable parameters close half of the defined gap for Llama 3.1 8B on selected multiple-choice tasks; the experiment changes weights. The gap's denominator and broader information-theoretic interpretation need their own checks. [Elicitation f1–f3, v1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Quantifying%20Elicitation%20-%20Small%20Updates%20and%20Conditional%20Performance%20Ceilings.md)
- **Release-time capability can understate what downstream actors assemble.** The non-model-gains framework includes inference, tools/scaffolds, restricted assets and even narrow fine-tuning. Its governance recommendations are conceptual and supply no operational uplift threshold. [Goemans f1–f2, f6–f8, v1–v4](../sources/AI%20policy%20and%20governance/2026-10-12/Comprehensive%20AI%20governance%20requires%20addressing%20non-model%20gains.md)
- **The records do not establish a general annual rate for post-training progress.** Ho's roughly 10× all-training estimate is explicitly subjective. Neither a sigmoid fit nor a theoretical elicitation diagnostic supplies a population-wide capability bound. [Ho 2026 v1, v5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20least%20understood%20driver%20of%20AI%20progress.md), [EDL f1–f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Excess%20Description%20Length%20-%20Algorithm%20Dependence%20and%20Formula%20Cautions.md)

## Facts

- Kraishan reports GPT-5.1 producing roughly 116–118 tokens across positive requested ceilings while other models exceed caps; requested ceilings do not establish a comparable increase in effective reasoning compute. [The Long Road to the Same Answer: Cognitive Bias Under Escalating Reasoning Budgets in Large Language Models c2i-20261015-062-f2](../sources/Epistemics%20and%20persuasion/2026-10-15/The%20Long%20Road%20to%20the%20Same%20Answer%20Cognitive%20Bias%20Under%20Escalating%20Reasoning%20Budgets%20in%20Large.md).

### RL compute-response curves

ScaleRL's Meta-led study spends over 400,000 GB200 GPU-hours. It fits a sigmoid with asymptote, efficiency exponent and midpoint to mean pass rate on 1,000 in-distribution Polaris-53k prompts. The 8B curve fitted to 50,000 GPU-hours follows an extension to 100,000; other axes similarly use half-budget fits. Generalization is explicitly outside a full characterization, and multi-turn/agentic settings remain future work. [ScaleRL f1–f3, f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md)

The recipe's reported asymptotic reward is .61, with ±.02 across three repeats. Loss aggregation, normalization, curriculum and off-policy algorithm often change efficiency rather than the ceiling; recipe rankings can reverse. A 17B×16 MoE exceeds the 8B model's performance with one-sixth of its RL compute. Hardware-hours are the cost unit, so these are not directly comparable to pretraining FLOP gains. The lab assembled and graded its own recipe against reimplementations; the library record did not read those implementation appendices. [ScaleRL f4–f6 and Methods and limits](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md)

- DAPO reports AIME improvement from its initial GRPO thirty to fifty, against DeepSeek's reported forty-seven. These mathematical-task experiments do not establish general cross-domain capability gains. [DAPO - An Open-Source LLM Reinforcement Learning System at Scale f1](../sources/AI%20infrastructure%20security/2026-10-17/DAPO%20-%20An%20Open-Source%20LLM%20Reinforcement%20Learning%20System%20at%20Scale.md).

### Initialization, task coverage and scale comparisons

| Proposition | Evidence and limits |
|---|---|
| More pretraining changes local RL returns in a controlled domain. | Shen et al. sweep 36 pretraining/RL combinations in 5M–1B chess models; evaluation uses 1,480 puzzles, with aggregate results excluding the hardest bin. The local RL slope rises approximately linearly with log pretraining tokens. This is a local fit, not unbounded linear improvement. [Shen f1–f2, f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md) |
| Optimal allocation and improvement depend on metric and budget. | The chess study reports optimal RL fractions around 20% at a 50M budget and 28% at 680M in its units. RL helps pass@1 more than pass@16; hard puzzles can gain rare correct moves and reinforced incorrect moves. Its text-language transfer is one 1B OLMo-2 case with 14 checkpoints. Authors explicitly disclaim quantitative language-model predictions. [Shen f3–f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md) |
| Ring-Zero's scale comparison is informative but not an isolated capacity intervention. | The 1T/63B-active and 104B/7.4B-active MoEs differ in scale and training behavior. At 3,600 steps the larger reaches 89.06% AIME 2024; at 5,200 the smaller reaches 71.72% and needs a hand-designed reward. Two related models do not establish a fundamental universal prerequisite. [Ring-Zero f1, f6](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md) |
| “Zero RL” includes self-generated supervised training and learned judging. | After first-stage RL the base model is fine-tuned for three epochs on filtered model outputs; later correctness rewards use a Qwen judge. AIME pass@1 is averaged over 64 runs. The claimed human readability advantage is judged by an LLM, without a reported human study. [Ring-Zero f2–f5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md) |

### Adaptation and elicitation diagnostics

Donoway and colleagues train random subsets of LoRA parameters in selected 1–8B pretrained models. Llama 3.1 8B closes half of the defined task-performance gap with fewer than 100 trainable parameters. This is selected multiple-choice, weight-changing adaptation. It neither means 50% accuracy nor recovers half of every latent ability. The gap uses a full-finetuning or fitted ceiling, whichever is higher; that denominator is retained draft evidence, not one of the importer's two checked facts. [Elicitation f1–f3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Quantifying%20Elicitation%20-%20Small%20Updates%20and%20Conditional%20Performance%20Ceilings.md)

Excess description length compares first-exposure sequential coding cost with final held-out loss times sample count. The authors explicitly make it optimizer-dependent. Their non-negativity theorem is in expectation, under a population-monotonic algorithm, i.i.d. data and independent same-distribution test sample. It is a sufficient-condition result, not a per-run guarantee or an intrinsic measure of knowledge. The retained formula corrections were not independently re-proved for this synthesis. [EDL f1–f2 and Further draft analysis](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Excess%20Description%20Length%20-%20Algorithm%20Dependence%20and%20Formula%20Cautions.md)

- Cyber-Zero reports 64.8% InterCode-CTF, 6.3% NYU and 10.0% Cybench greedy pass@1 for an 8B agent. The benchmarks do not establish quantized consumer deployment or real-world compromise rates. [Cyber-Zero - Small-model cybersecurity agents f2](../sources/AI%20infrastructure%20security/2026-10-17/Cyber-Zero%20-%20Small-model%20cybersecurity%20agents.md).

- TinyZero's January 2025 snapshot advertises inexpensive Countdown training that elicits verification/search behavior in a small pretrained model; the price excludes base-model creation and does not demonstrate full recreation of frontier DeepSeek-R1. [Pan 2025 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/TinyZero%20-%20Dated%20small-task%20reproduction%20(2025).md).

### Downstream system gains and governing the gap

Goemans and colleagues classify inference, systems and asset gains. Their systems category includes narrow fine-tuning, so “non-model” does not mean unchanged weights. They focus on elicitation failure, one of three proposed governance failure modes, and ask what an actor with given resources can elicit over a given timespan. Examples of thousandfold data-equivalent gain and token-intensive benchmark wins repeat other studies not read for that source record; this topic adds no independent multiplier from them. [Goemans f1–f6](../sources/AI%20policy%20and%20governance/2026-10-12/Comprehensive%20AI%20governance%20requires%20addressing%20non-model%20gains.md)

The paper retains model-level governance and marks its intervention table preliminary. It supplies no threshold for significant downstream uplift and says cloud-level commercial, technical and legal feasibility needs further investigation. Nine authors are at DeepMind and two at GovAI; spreading obligations downstream could also serve developer interests. Those affiliations and a broad policy argument are distinct from implemented controls or evaluated enforcement. [Goemans f7–f8, v2–v3 and Who is behind it](../sources/AI%20policy%20and%20governance/2026-10-12/Comprehensive%20AI%20governance%20requires%20addressing%20non-model%20gains.md)

## Views

| Who | Assessment and weight |
|---|---|
| Khatri and colleagues, Meta-led ScaleRL | Lower-budget runs can predict higher-budget performance; longer generations and larger batches can raise the ceiling. Mechanism evidence is strongest within their math-heavy distribution and tested extension. [ScaleRL v1–v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md) |
| Shen and colleagues | RL deserves a growing budget share after sufficient pretraining, and is not uniform sharpening. Controlled chess evidence supports task/metric dependence; broader transfer remains limited. [Shen v1–v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md) |
| Tang and colleagues, Ring-Zero | Scale is fundamental; RL first discovers then sharpens and cannot invent concepts absent from pretraining. The prerequisite/general novelty language exceeds the two-model evidence, and the prose is promotional. [Ring-Zero v1–v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md) |
| Donoway and colleagues | Information-constrained adaptation can help distinguish elicitation and teaching. The record's interpretation is partly retained draft assessment; an exhaustive latent ceiling is not established. [Elicitation v1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Quantifying%20Elicitation%20-%20Small%20Updates%20and%20Conditional%20Performance%20Ceilings.md) |
| Goemans and colleagues | Complement developer governance with duties for significant system uplift and research on agents/clouds; forecasting is difficult to make decisive for frontier safety. Conceptual, with no tested threshold or implementation result. [Goemans v1–v5](../sources/AI%20policy%20and%20governance/2026-10-12/Comprehensive%20AI%20governance%20requires%20addressing%20non-model%20gains.md) |
| Anson Ho | Post-training progress is poorly measured; his around-10× all-training annual rate has subjective 80% range 2–50×. He calls for explicit post-training estimates and larger ablations. Personal opinion, not a fitted RL trend. [Ho 2026 v1, v5](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20least%20understood%20driver%20of%20AI%20progress.md) |

## Contradictions

- **Discovery versus sharpening.** Chess can surface moves nearly absent before RL, while Ring-Zero says missing concepts cannot be invented. Rare initial moves, novel compositions and genuinely absent concepts are different targets; these studies do not jointly resolve a universal novelty claim. [Shen f5, v2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md), [Ring-Zero v2–v3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md)
- **Predictable ceiling versus insufficient saturation.** ScaleRL's tested fit supports an extension within its distribution; Shen notes the asymptote is hard to identify without long enough runs. A fitted asymptote does not certify that another recipe, budget or distribution cannot exceed it. [ScaleRL f2–f4, v4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md)
- **Names can conceal the treatment.** Ring-Zero's zero RL includes supervised self-training; Goemans's non-model gains include weight updates; the LoRA experiment is adaptation. Carry the actual intervention beside each label. [Ring-Zero f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md), [Goemans f2](../sources/AI%20policy%20and%20governance/2026-10-12/Comprehensive%20AI%20governance%20requires%20addressing%20non-model%20gains.md), [Elicitation f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Quantifying%20Elicitation%20-%20Small%20Updates%20and%20Conditional%20Performance%20Ceilings.md)

## Key numbers

| Measure | Value and scope |
|---|---|
| ScaleRL prediction extension | 50,000 → 100,000 GB200 GPU-hours on 8B, 1,000 in-distribution prompts. [ScaleRL f1–f3](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md) |
| ScaleRL fitted reward | .61 ± .02 across three runs; not general task coverage. [ScaleRL f4](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md) |
| Chess study | 36 combinations, 5M–1B parameters, 1,480 puzzles. [Shen f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md) |
| Selected elicitation result | Fewer than 100 trainable parameters to close half the defined gap, Llama 3.1 8B. [Elicitation f2](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Quantifying%20Elicitation%20-%20Small%20Updates%20and%20Conditional%20Performance%20Ceilings.md) |
| Ring-Zero scale comparison | 89.06% versus 71.72% AIME 2024 at unequal steps and different models. [Ring-Zero f6](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md) |

## Open questions

## Gaps

- Calendar-time estimates of post-training efficiency progress, separated from model scale, recipe choice and inference budget.
- Held-out multi-turn/agentic transfer and extensions beyond one budget doubling.
- Independent studies isolating scale, initialization and reward design rather than comparing two developer models.
- Resource-bounded, reproducible capability searches that estimate both attained performance and what remains untested.
- Audited elicitation denominators and empirical validation of theoretical diagnostics; retained draft observations are not new verified measurements.
- A measured system-uplift threshold, responsible adopter and evaluated cloud enforcement design for the governance proposals.

## Sources

- [Cyber-Zero: Training Cybersecurity Agents without Runtime](../sources/AI%20infrastructure%20security/2026-10-17/Cyber-Zero%20-%20Small-model%20cybersecurity%20agents.md) · tier 1 · paper · 2025
- [Excess Description Length of Learning Generalizable Predictors](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Excess%20Description%20Length%20-%20Algorithm%20Dependence%20and%20Formula%20Cautions.md) · tier 1 · paper · 2026
- [Comprehensive AI governance requires addressing non-model gains](../sources/AI%20policy%20and%20governance/2026-10-12/Comprehensive%20AI%20governance%20requires%20addressing%20non-model%20gains.md) · tier 2 · paper · 2026
- [DAPO: An Open-Source LLM Reinforcement Learning System at Scale](../sources/AI%20infrastructure%20security/2026-10-17/DAPO%20-%20An%20Open-Source%20LLM%20Reinforcement%20Learning%20System%20at%20Scale.md) · tier 2 · paper · 2025
- [Quantifying Elicitation of Latent Capabilities in Language Models](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Quantifying%20Elicitation%20-%20Small%20Updates%20and%20Conditional%20Performance%20Ceilings.md) · tier 2 · paper · 2025
- [The Art of Scaling Reinforcement Learning Compute for LLMs](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20Art%20of%20Scaling%20Reinforcement%20Learning%20Compute%20for%20LLMs.md) · tier 2 · paper · 2025
- [The least understood driver of AI progress](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/The%20least%20understood%20driver%20of%20AI%20progress.md) · tier 2 · post · 2026
- [The Long Road to the Same Answer: Cognitive Bias Under Escalating Reasoning Budgets in Large Language Models](../sources/Epistemics%20and%20persuasion/2026-10-15/The%20Long%20Road%20to%20the%20Same%20Answer%20Cognitive%20Bias%20Under%20Escalating%20Reasoning%20Budgets%20in%20Large.md) · tier 2 · paper · 2026
- [Ring-Zero: Scaling Zero RL to a Trillion Parameters for Emergent Reasoning](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Ring-Zero%20-%20Scaling%20Zero%20RL%20to%20a%20Trillion%20Parameters%20for%20Emergent%20Reasoning.md) · tier 3 · paper · 2026
- [TinyZero](../sources/AI%20infrastructure%20security/2026-10-17/TinyZero%20-%20Dated%20small-task%20reproduction%20(2025).md) · tier 3 · webpage · 2025
- [Understanding Reasoning from Pretraining to Post-Training](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Understanding%20Reasoning%20from%20Pretraining%20to%20Post-Training.md) · tier 3 · paper · 2026
