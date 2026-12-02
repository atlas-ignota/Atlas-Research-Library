---
type: source
kind: post
title: "What went into training DeepSeek-R1?"
author: ["Erdil, Ege"]
publisher: "Epoch AI — Gradient Updates"
link: "https://epoch.ai/gradient-updates/what-went-into-training-deepseek-r1"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
issued: 2025-01-31
license: "Creative Commons Attribution"
status: unreviewed
standing: noncanonical
---

# What went into training DeepSeek-R1

**Provenance.** Read the January 31, 2025 article's training calculation and concluding qualifications. Found by tracing a potential estimate-versus-later-declaration case. This predates the September 2025 Nature supplementary cost disclosure in [[DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning]].

**Who is behind it.** Ege Erdil, an Epoch researcher writing an informal Gradient Updates analysis. The page states these posts represent the author's views and need not reflect Epoch's institutional position. The calculation uses published model architecture and extrapolated training settings, not direct observation of the run.

## Facts

- Initial R1-Zero reasoning RL is estimated at "6.1e23 FLOP, or around $1M" conditional on MFU resembling pretraining (RL training for R1-Zero). As of January 31, 2025; original outside estimate, not a developer declaration. ^f1
- Batch and group sizes are borrowed: "B = 1024 and G = 64" from prior work. Erdil calls this "the biggest source of uncertainty" and says B=512 would make his cost estimates a factor 2 too high (same section). Same date; original explicit uncertainty. ^f2
- His overall GPU-time dollar estimate for training R1 starting from V3 is "around $1M"; he is "about equally likely to be wrong in either direction" (Subsequent training for R1). Same date; original informal central estimate without a numerical confidence interval. ^f3
- The estimate excludes "compute costs of experiments, personnel costs, administrative overhead" (same section). Same date; original scope limitation. It is not the full R1 research/development budget. ^f4

## Views

- Erdil finds underreporting claims about V3 implausible and argues its disclosed chip-hours are consistent with its architecture (Training, Pre-training; Summary). His reasoning includes an estimated 23% MFU and communication bottlenecks, not access to training logs. ^v1

## Summary

Erdil separates V3 pretraining from the reinforcement-learning and fine-tuning work that produced R1. Using architecture, inferred gradient steps, response lengths and prior-paper batch settings, he estimates initial R1-Zero RL at 6.1e23 FLOP. He converts this to about $1 million under a utilization assumption similar to pretraining. The final R1 process has additional stages, but uncertainty about batch size and the second RL run leads him to keep the overall post-V3 GPU-time estimate around $1 million rather than simply doubling it.

This is an unusually useful early estimate because its uncertainty is stated plainly. The key batch/group parameters were not given in the original paper. He explicitly considers a batch half as large and notes the factor-two effect. Experimental runs, staff and overhead are excluded.

DeepSeek's later Nature supplement declares 147,000 H800 GPU-hours and $294,000 at $2 per GPU-hour for R1-Zero, SFT-data creation and R1. That dollar total is about 3.4 times below the early $1 million central estimate. This is a later-disclosure comparison of GPU-time cost with approximately matching official-run scope, rather than a measured FLOP disagreement. The developer table has no measured MFU, and the early 6.1e23 figure covers the initial RL phase rather than exactly the table's total. The discrepancy should therefore retain units, phases, dates and assumptions.

## Key numbers

- Early R1-Zero estimate 6.1e23 FLOP; overall post-V3 GPU-time estimate approximately $1M (f1, f3).
- B 1024/G 64 assumed; possible B 512 reduces estimate twofold (f2).

## Methods and limits

Informal arithmetic reconstruction from published architecture/settings with uncertain batch parameters and utilization. No run telemetry or regulator finding. Later-declaration comparison added by this lane from the Nature supplement, not presented by the January article itself.
