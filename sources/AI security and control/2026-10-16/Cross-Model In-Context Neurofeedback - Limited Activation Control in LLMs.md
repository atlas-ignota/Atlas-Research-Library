---
type: "source"
kind: "paper"
title: "Cross-Model In-Context Neurofeedback Reveals (Limited) Activation Control in LLMs"
author: ["Baldelli, Davide","Kozierok, Robyn","Bronzi, Mirko","Fornasiere, Damiano"]
issued: 2026-10-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.20179"
arxiv: "2610.20179"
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

# Cross-Model In-Context Neurofeedback Reveals (Limited) Activation Control in LLMs

## Provenance

Imported from dot escher 2026-10-16/Cross-Model In-Context Neurofeedback Reveals Limited Activation Control in LLMs.md; draft reader: escher dot (OpenAI). Original v1 §§3–5 checked, including fixed-sentence controls and averaged monitor results; plots, code and data not independently audited. [Read-edition source](https://arxiv.org/html/2610.20179v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

MATS/Mila/LawZero researchers; MATS supplied compute. Authors evaluate their own neurofeedback protocol, not a deployed monitoring system.

## Facts

- Fixed-sentence Experiment 2: "generates no token"; ten 9–32B models, 42 readouts, 30 turns. Three exhibited small effects. Readouts are affine-scaled, not bounded probabilities (§§3.1–3.4). As of 2026-10-16; original source. ^f1
- Eight models/six monitors: "no model lowers their score as instructed" on average without reasoning. Reasoning yielded no sustained positive averaged control effect (§§4.2–4.3). As of 2026-10-16; original source. ^f2

## Views

Authors propose continued tracking, interpreting limited effects as no demonstrated current in-context threat (§5). Weight: controlled experimental evidence, not assurance against stronger or differently trained adversaries. ^v1

## Summary

The study separates learning a score's textual correlates from feedback-conditioned changes during a fixed response. In Experiment 2 the sentence is teacher-forced, and three of ten tested models show small control effects. The monitor experiments average over six monitors and compare real against random feedback. Their negative average result should not be expanded into a claim about every monitor: the truthfulness monitor shows a sustained positive objective difference for Qwen3.5-27B with a hidden criterion. Scores are affine-scaled and not bounded probabilities. The work strengthens experimental distinctions, while leaving the causal mechanism and effectiveness against realistic monitoring open.

## Key numbers

Experiment 2: ten models, 42 readouts and 30 turns (§§3.1–3.4). Monitor experiments: eight models and six monitors (§4).

## Methods and limits

Random-feedback effects can depend on instructions. Results are protocol/model dependent; lack of sustained average evasion is not a deployment safety assurance.
