---
type: source
kind: paper
title: "The Distillation Game: Adaptive Evaluations & Efficient Defenses"
author: ["Allouah, Youssef", "Haghifam, Mahdi", "Koyejo, Sanmi", "Shokri, Reza"]
issued: 2026-05-21
publisher: "arXiv"
arxiv: "2605.22737"
link: "https://arxiv.org/abs/2605.22737"
edition: "arXiv v4, 2026-10-07"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Distillation Game: Adaptive Evaluations & Efficient Defenses

**Provenance.** Forward-citation search from ADS; read current v4 §§2–4 and Appendix C, with Table 1 visually checked. Earlier versions used the title The Distillation Game: Adaptive Attacks & Efficient Defenses; they are the same work. Bibliography verified. PDF cached; republication basis remains unresolved under the arXiv non-exclusive deposit license.

**Who is behind it.** v4 affiliations are Stanford, Toyota Technological Institute at Chicago, Stanford and National University of Singapore; the first two authors note work at Simons Institute. Independent ADS evaluation, with no shared ADS authors, but authors also propose the PoE competitor whose comparison they conduct.

## Facts

- Teacher/proxy/student are DeepSeek-R1-Distill-Qwen-7B/Qwen2.5-3B/Llama-3.2-3B. GSM8K has "5,238/2,246/1,319" train/holdout/test prompts; MATH has 5,000/2,500/5,000 (§4.1; Appendix C.1). One trace per training prompt; rank-128 LoRA for three epochs. The adaptive attack performs "no prompt selection, additional querying, or trace rewriting" (§4.1), changing example weights using estimated downstream learning value. Original experiments, as of 2026-10-07. ^f1
- GSM8K: ordinary teacher 87.22%, passive/adaptive students 57.24/56.74%; ADS λ=0.052 teacher 82.13%, passive/adaptive 34.33/51.50%; PoE γ=0.65 teacher 81.61%, passive/adaptive 39.26/49.46% (Table 1, p.7, visually checked). Entries report "standard error of the mean over 3 seeds"; ADS SEMs are 0.43/0.17/1.46 points, respectively. Original independently authored ADS test and self-test of PoE, 2026-10-07. ^f2
- MATH: ordinary teacher 61.78%, passive/adaptive 15.17/15.29%; ADS λ=0.08 teacher 61.16%, passive/adaptive 8.96/13.45%; PoE γ=0.75 teacher 60.07%, passive/adaptive 9.00/12.92% (Table 1, visually checked). Generation-time ratios, labelled "Time Cost", are 2.93×/1.64× on GSM8K and 3.85×/2.33× on MATH for ADS/PoE versus ordinary generation. Original measurements, 2026-10-07. ^f3

## Views

- Allouah and colleagues argue that passive evaluations overstate protection: adaptive reweighting leaves only about five student accuracy points of ADS benefit on GSM8K despite about five teacher points lost (§4.2). They favor assessing runtime and auditability alongside both accuracies, without claiming universal PoE dominance. ^v1

## Summary

A game-theoretic formulation treats the defender as choosing which outputs to release and the attacker as emphasizing valuable released examples. The implementable attack scores traces using their gradient alignment with a local downstream objective, then exponentially reweights training. It needs local validation data/objective access, but no extra teacher calls or watermark detector.

Under the same collected traces, adaptive students recover much of the capability missing under passive ADS training. The GSM8K passive-to-adaptive change is 17.17 points; MATH recovery is smaller and noisier. Teacher utility is independently reduced by the defence. Runtime measurements exceed the original ADS operation-count estimate in these settings.

PoE mixes teacher and proxy probabilities without gradient estimates during decoding. It is cheaper in the reported configuration but still leaks substantially under adaptive training. A Claude-judge auditability study, with a blinded 30-trace human check, favors PoE's rationale readability. This remains the proponents' evaluation of their own alternative.

## Key numbers

- ADS GSM8K passive 34.33→adaptive 51.50%; ordinary adaptive 56.74% (Table 1; f2).
- ADS MATH passive 8.96→adaptive 13.45%; ordinary adaptive 15.29% (Table 1; f3).
- ADS/PoE generation-time ratios 2.93/1.64 on GSM8K, 3.85/2.33 on MATH (Table 1; f3).

## Methods and limits

One teacher/student triple and two mathematics benchmarks. Reweighting needs an estimated downstream loss; this is a specific adaptive attacker, not a guarantee for arbitrary distillers. Later v4 filtering and proxy-size ablations use regenerated traces and different strengths, not repetitions of Table 1. No distributed-account experiment or provider intervention test. Compare [[What Does It Mean to Break a Distillation Defense]] for different, cheaper post-processing assumptions.
