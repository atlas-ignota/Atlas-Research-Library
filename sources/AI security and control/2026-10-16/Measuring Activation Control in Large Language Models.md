---
type: "source"
kind: "paper"
title: "Measuring Activation Control in Large Language Models"
author: ["Kowalski, Marek Mateusz","Rivera, Joshua Fonseca","Macar, Uzay","Africa, David Demitri"]
issued: 2026-08-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.21664"
arxiv: "2608.21664"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Measuring Activation Control in Large Language Models

## Provenance

Imported from dot escher 2026-10-16/Measuring Activation Control in Large Language Models.md; draft reader: escher dot (OpenAI). Original v1 method and figure captions checked; captions are text evidence, not an independent visual audit of the plotted data. [Read-edition source](https://arxiv.org/html/2608.21664v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Safety-oriented benchmark authors; Africa lists UK AI Security Institute affiliation. The paper acknowledges ERA, Coefficient Giving, SPAR and BlueDot support. Authors assess their own experiment.

## Facts

- 25 instruction-tuned models (4–744B) transcribe neutral sentences under concept-thinking/suppression instructions, retaining ≥0.85-similarity outputs: "copy is correct" (§2). As of 2026-10-16; original source. ^f1
- Probes train on independent text and read output activations, "never the instruction tokens" (§2; Appendix B). As of 2026-10-16; original source. ^f2
- Nine-model probe suppression detection falls to "5–21%" at 1% FPR, versus near-ceiling engagement except two newest architectures (Fig.10). Suppression approximates never-mentioned baseline (§3.3). As of 2026-10-16; original source. ^f3
- Gemma 3 27B NLA: 32% engagement mentions, "0 of 500" suppression (Fig.11). As of 2026-10-16; original source. ^f4

## Views

Authors urge tracking controllability (§4). Weight: useful toy-task evidence, not deployment validation. ^v1

## Summary

Models transcribe neutral text under instructions to engage with or suppress a concrete concept. Correct-copy filtering permits small differences rather than enforcing identical outputs. Probes trained on separate text read output activations, excluding instruction tokens. Engagement and suppression have markedly different monitor visibility; suppression approximates the never-mentioned baseline in the tested task. This establishes an important task-conditioned measurement effect without showing that a model can sustain malicious intent and consequential behavior while evading a hardened deployment monitor. The visible instruction itself would also be available to transcript monitoring.

## Key numbers

25 models, 4–744B parameters (§2); nine-model panel suppression detection 5–21% at 1% FPR (Fig.10 caption); Gemma 3 27B NLA 0/500 suppression mentions (Fig.11 caption).

## Methods and limits

Concrete safe concepts, unhardened monitors, retained outputs with at least 0.85 case-insensitive sequence similarity. No deployment test or independent replication.
