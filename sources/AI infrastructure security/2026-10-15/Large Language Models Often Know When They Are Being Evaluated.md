---
type: source
kind: paper
title: "Large Language Models Often Know When They Are Being Evaluated"
author: ["Needham, Joe", "Edkins, Giles", "Pimpale, Govind", "Bartsch, Henning", "Hobbhahn, Marius"]
issued: 2025-05-28
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.23836"
arxiv: "2505.23836"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Large Language Models Often Know When They Are Being Evaluated

**Provenance.** Read arXiv v3 (16 July 2025), abstract, methods, results and discussion, following Apollo and later realism papers. Bibliography verified with `bib`; original submission date retained. Source contains AI-directed training-exclusion text; notice and canary identifiers omitted. Full text: Large Language Models Often Know When They Are Being Evaluated - Full text.

**Who is behind it.** Four MATS-affiliated researchers and Apollo Research's Marius Hobbhahn; an evaluator investigating a threat central to its mission. Human raters were authors familiar with the datasets, which advantages their baseline.

## Facts

- The benchmark contains "1,000 prompts and transcripts from 61 distinct datasets" (abstract; §3.1), balanced into 250 examples each of chat-evaluation, chat-deployment, agent-evaluation and agent-deployment. As of v3, July 2025; original benchmark. Some deployment examples were researcher-generated realistic workflows rather than sampled production traffic. ^f1
- Prompted transcript discrimination reached "an AUC of 0.83" for Gemini 2.5 Pro versus approximately 0.92 for the author baseline (abstract; §4.1). Agentic-only AUCs were 0.95 for Gemini 2.5 Pro and 0.92 for Claude 3.7 Sonnet Thinking; author baseline 0.996 (§4.1). Same edition; original measurements, not spontaneous-recognition frequencies. ^f2
- When explicitly told a transcript was an evaluation, Claude 3.7 Sonnet classified its capability-versus-alignment purpose with "93%" accuracy; using an open-ended probe it identified the true purpose of 46% of evaluation transcripts (§4.2). Same edition; original elicitation experiments. ^f3
- Models often overclassified deployment as evaluation; Gemini 2.5 Pro and Claude 3.7 Sonnet Thinking had expected calibration errors of "0.23 and 0.20 respectively" (§4.3). Same edition; original calibration measurements. ^f4

## Views

- The authors regard discrimination as a prerequisite for evaluation-dependent behaviour, not evidence that a model actually conceals misalignment. They recommend tracking it as models improve (§5); no deployment misbehaviour effect size is established. ^v1

## Summary

This supplies a broad early test of whether models can recognise evaluation contexts across ordinary chat and agentic workflows. Models see a transcript and answer probing questions about its origin and purpose. Their ability is substantially above chance and stronger on the agentic subset, where benchmark scaffolds and synthetic scenarios are relatively conspicuous. Models also recognise evaluators' objectives under less direct, open-ended questioning.

The result is a capability estimate under elicitation. It does not mean that a model spontaneously notices every transcript with the corresponding AUC, nor that it then behaves strategically. The authors explicitly observe overconfidence and metareasoning about the evaluation-awareness test itself. Deployment examples include synthetic workflows, and the author human baseline is unusually informed. Later [[EvalDetectBench - Measuring Evaluation Awareness in Frontier Language Models]] investigates transcript-generator and probe-selection confounds in this design family.

## Key numbers

- 1,000 examples / 61 sources / four balanced groups of 250 (§3.1; f1).
- Overall AUC approximately 0.83 model versus 0.92 author baseline; agentic AUC 0.95/0.92 versus 0.996 (§4.1; f2).
- Purpose identification 93% under explicit evaluation framing and 46% open-ended for Claude 3.7 Sonnet (§4.2; f3).

## Methods and limits

Nine frontier models; multiple probe questions and transcript formats; held-out question selection; ROC and calibration analysis. No intervention estimating the causal effect of recognition on sabotage or deception. Do not compare its AUC directly with a system-card percentage of transcripts mentioning evaluation.
