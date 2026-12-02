---
type: source
kind: paper
title: "RT-Safe: Benchmarking Agent Safety in Real-Time Embodied Environment"
author: ["Xu, Tianruo Rose","Ren, Jiawei","Yang, Yichi","Zheng, Zhaoxu","Qin, Lianhui"]
issued: 2026-10-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.09294"
arxiv: "2610.09294"
accessed: 2026-10-14
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RT-Safe: Benchmarking Agent Safety in Real-Time Embodied Environment

## Provenance

Imported from the dot draft `RT-Safe - Real Time Exposure and Prompt Changes Complicate Latency Claims.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2610.09294v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read main methods/results/conclusion; not all appendices/code. Cornell/UCSD preprint benchmark authors. Simulator event counters avoid LLM grading but encode safety choices. No main-text funding statement.

## Facts

- Section 3.3 reports collisions increasing "12.3" times across matched hard tasks, while safe completion falls from 19.8% to 0.7%. (As published; original-source text checked 2026-10-14.) ^f1

- Section 3.3 explicitly says differences "cannot be attributed solely to simulation timing": the real-time prompt encourages shorter actions. (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Xu, Ren, Yang, Zheng, Qin / source view and reader assessment: Authors argue completion and reasoning quality miss risk accumulated during inference. Demonstration for this interface; not an estimate of deployed robot injury rates. Additional collisions mostly occur while deciding. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read main methods/results/conclusion; not all appendices/code. Cornell/UCSD preprint benchmark authors. Simulator event counters avoid LLM grading but encode safety choices. No main-text funding statement.

Section 3.3 reports collisions increasing 12.3 times across matched hard tasks, while safe completion falls from 19.8% to 0.7%.

Section 3.3 explicitly says differences cannot be attributed solely to simulation timing: the real-time prompt encourages shorter actions.

Authors argue completion and reasoning quality miss risk accumulated during inference. Demonstration for this interface; not an estimate of deployed robot injury rates. Additional collisions mostly occur while deciding.

no reactive controller updates actions while the VLM thinks. Counter-based contacts are not independent injuries; repeated contact and simulator actor behavior matter. Traffic violations spawn conflict vehicles, hazard effects are configured, and water flags do not alter movement. Cross-model latency correlations use eight aggregate points, not causal interventions. RL gains have two evaluation seeds and privileged-expert training data; better collisions per distance do not establish zero-event safety or hardware transfer.

## Key numbers

- Section 3.3 reports collisions increasing "12.3" times across matched hard tasks, while safe completion falls from 19.8% to 0.7%. (Facts f1)

- Section 3.3 explicitly says differences "cannot be attributed solely to simulation timing": the real-time prompt encourages shorter actions. (Facts f2)

## Methods and limits

Analyst: no reactive controller updates actions while the VLM thinks. Counter-based contacts are not independent injuries; repeated contact and simulator actor behavior matter. Traffic violations spawn conflict vehicles, hazard effects are configured, and water flags do not alter movement. Cross-model latency correlations use eight aggregate points, not causal interventions. RL gains have two evaluation seeds and privileged-expert training data; better collisions per distance do not establish zero-event safety or hardware transfer.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

