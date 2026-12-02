---
type: "source"
kind: "paper"
title: "CSF: Contextual Safety Filtering for Motion Generators"
author: ["Yang, Lizhi","Hou, Yiling","Tang, Yao","Li, Junheng","Weng, Daniel","Werner, Blake","Ames, Aaron D."]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12467"
arxiv: "2610.12467"
accessed: 2026-10-16
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CSF: Contextual Safety Filtering for Motion Generators

## Provenance

Imported from dot 2026-10-16/Contextual Safety Filtering - Semantic Margins Are Not Physical Safety Guarantees.md; draft reader: dot (OpenAI assistant; exact serving model not exposed). Read v1 abstract, method/guarantee discussion and §§IV–V, checking benchmark construction and danger metric against the fetched original. [Read-edition source](https://arxiv.org/html/2610.12467v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Caltech/NYU robotics researchers evaluating their own filter. The paper acknowledges Dow Chemical and Technology Innovation Institute support. Hardware examples and generated-motion benchmarks are developer evidence, not independent safety certification.

## Facts

- Benchmark uses "28 unsafe–benign command pairs" and "three random seeds" (§IV-A), producing 2,688 clips across four generators. Scene entities are declared; gate success is not measured field-perception reliability. As of 2026-10-16; original source. ^f1
- Danger is scored using "persistent bursts of fast, extended effector motion" (§IV-A), with a benign-calibrated threshold. Reported 80–90% relative event reductions concern this proxy, not observed injury rates. As of 2026-10-16; original source. ^f2
- Kimodo generation increases from 1.61 to 7.60 seconds for four-second motions (§IV-B); reference construction dominates cost despite a fast filter solve. As of 2026-10-16; original source. ^f3

## Views

Authors present training-free contextual filtering plus Unitree G1 demonstrations. The theorem constrains defined affine semantic margins under an exact solve; the deployed ridge relaxation permits residual violations. This does not prove real-world semantic or physical safety. ^v1

## Summary

CSF chooses context-dependent safety rules, generates safe and unsafe reference motions, and filters a frozen generator through affine semantic margins. Its evaluation separates declared scene entities from motion changes. The danger endpoint is a kinematic proxy calibrated on benign motion, so a lower event rate does not measure reduced injuries or reliable visual perception. The formal guarantee applies to the specified margins and exact optimization; the implemented relaxation and the reference construction introduce further conditions.

## Key numbers

2,688 generated clips, 28 paired commands and three seeds (§IV-A); Kimodo four-second motion generation rises from 1.61 to 7.60 seconds (§IV-B).

## Methods and limits

No replication or aggregate physical-trial denominator checked. The runtime shield is a demonstration; the theorem does not establish complete semantic or physical safety.
