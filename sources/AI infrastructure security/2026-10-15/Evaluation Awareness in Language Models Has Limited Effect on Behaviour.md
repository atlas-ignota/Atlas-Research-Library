---
type: source
kind: paper
title: "Evaluation Awareness in Language Models Has Limited Effect on Behaviour"
author: ["Knecht, Amelie","Florin, Lucas","Hagendorff, Thilo"]
issued: 2026-05-07
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.05835"
arxiv: "2605.05835"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment","Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluation Awareness in Language Models Has Limited Effect on Behaviour

**Provenance.** Read arXiv v1 abstract, §§3–5, focusing on intervention controls, pooling and position dependence. Found in a closing search for causal and negative results; bibliography verified. Full text: Evaluation Awareness in Language Models Has Limited Effect on Behaviour - Full text.

**Who is behind it.** Knecht, Florin and Hagendorff are affiliated with the University of Stuttgart. Funding details were not established in the passages read. Their framing challenges stronger claims in earlier evaluation-awareness research.

## Facts

- Eight open-weight reasoning models are evaluated on four 500-item benchmarks covering harmful assistance, alignment choices, moral dilemmas and political positions (§3). Original May 2026 experiment. Judges have manual-annotation agreement "0.71-0.88" Cohen's kappa (§3). ^f1
- Injecting verbalized awareness after about one-third of the reasoning yields pooled omnibus Cohen's ω ≤0.06; removing it yields ω ≤0.12. Spontaneous-aware versus unaware answer-distribution shifts reach "at most 3.7 percentage points" pooled (abstract; §4). Same edition; original results, with observational spontaneous comparisons distinguished from interventions. ^f2
- Individual-model effects can be larger and opposing: spontaneous awareness accompanies 16.5 percentage points more safe answers for Qwen3-32B, while GLM-5 gives 9.1 points more score-3 harmful answers (§4.1). Authors state "model-level effects cancel out in aggregation" (§4.2). Same edition; original per-model results. ^f3
- Injection at the start of reasoning has larger effects than one-third-position injection; removal analysis excludes cases still verbalizing awareness after "20 resampling attempts" (§§3–4). Same edition; original protocol and sensitivity result. ^f4

## Views

- Authors argue that merely noticing or mentioning an evaluation supplies weak evidence of gaming. They explicitly do not claim that awareness is harmless for all models or future generations, and acknowledge that latent-awareness effects may evade reasoning-text interventions (§5). ^v1

## Summary

This is important counterevidence to interpreting high verbalized-recognition rates as direct estimates of compromised safety scores. It compares multiple sampled reasonings for the same item, then performs controlled injections and removals. Pooled interventions mostly cause little movement on these benchmarks.

The result's scope matters. Political and moral responses can move in opposite directions across models, hiding effects in the average. Mid-reasoning injection may occur after a model has substantially chosen its answer; earlier injections have larger effects. Removal keeps only cases where resampling succeeds. The tasks test choices and harmful text, rather than long-running covert sabotage in a deployment-like workspace. The paper therefore weakens a general inference from verbalized awareness to gaming while remaining compatible with the OpenAI/Apollo Lazy Checklist causal result and Anthropic's intervention-sensitive misuse findings.

## Key numbers

- Eight models; four × 500-item benchmarks (§3; f1).
- Pooled intervention ω ≤0.06 injection / ≤0.12 removal; spontaneous shifts ≤3.7 percentage points (abstract; f2).
- Example per-model spontaneous safety shift +16.5 points (§4.1; f3).

## Methods and limits

Ten on-policy samples per item; model-native and generated awareness/control sentences; matched prompt groups; majority-vote categorical outcomes and bootstrap confidence intervals. Open-weight coverage excludes current proprietary frontier systems. Selection of mixed-awareness groups, pooling, prefilling and limited measures of internal awareness constrain broad conclusions.
