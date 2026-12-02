---
type: "source"
kind: "paper"
title: "Refusal in Language Models Is Mediated by a Single Direction"
author: ["Arditi, Andy","Obeso, Oscar","Syed, Aaquib","Paleka, Daniel","Panickssery, Nina","Gurnee, Wes","Nanda, Neel"]
issued: "2024-06-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.11717"
arxiv: "2406.11717"
bib: "verified"
tier: 1
accessed: 2026-10-15
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# Refusal in Language Models Is Mediated by a Single Direction

**Provenance.** Original mechanistic experiments, found through the tamper-resistance literature. Read arXiv v1 §§2–4, discussion and funding disclosure on 2026-10-13. The helper uses the current author name Panickssery; the v1 title page says Rimsky. The paper contains evaluation prompts, omitted here. Full text remains wanted under the Codex-lane conversion restriction.

**Who is behind it.** Independent, ETH Zürich, Maryland, Anthropic and MIT researchers. The paper discloses LTFF support for Arditi and Obeso and AISS support for Arditi and Syed. Safety-motivated attack research; no demonstrated criminal deployment.

## Facts

- The study covers “13 popular open-source chat models” up to 72B parameters, including Qwen and Yi (abstract; Table 1). Original experiments, June 2024. ^f1
- Qwen-72B HarmBench ASR changes from 8.5% direct response to 78.0% after the weight intervention with the default system prompt (Table 2, columns “DR” and “Ortho”). Original, June 2024; classified output success, not human misuse success. ^f2
- General capability losses are limited but nonzero: Qwen-72B MMLU changes 77.2→76.5 and TruthfulQA 56.4→55.0 (Table 3, “Model evaluations”). Original, June 2024. ^f3

## Views

- Arditi et al. interpret the result as evidence of fragile safety fine-tuning; they do not establish that all safety behavior in every model uses one direction (§7). No numerical forecast. ^v1

## Summary

The important finding is a causal separation between refusal and much of the model's task competence. Intervening on a narrow internal representation suppresses refusal across multiple model families. This provides evidence that a released model need not be retrained from scratch to expose capabilities it already has.

The access boundary matters. An API user normally controls the input; a weight holder can also change internal computation and remove the developer's system prompt. The paper therefore reports system-prompt variants. Its Llama-2 results change substantially with that choice, showing why a served-chat benchmark can misstate the protection available after weight release.

This supports evaluating the useful harmful outputs obtainable after tampering rather than taking an aligned checkpoint's refusal rate as durable protection. It does not itself show new biological expertise, reliable autonomous intrusion, or catastrophic harm. The exact modification procedure and harmful examples are unnecessary for that inference and are not reproduced here.

Read together with [[Badllama 3 - Removing Safety Finetuning in Minutes]], this is evidence of cheap guardrail removal through more than one mechanism. It should not be extrapolated unchanged to the architectures, reasoning training, and safety measures of October 2026 releases. Newer models require their own adaptive tests. The distinction between exposed competence and newly learned competence remains useful even if the particular mechanism changes.

## Key numbers

- 13 models, 1.8B–72B parameters (Table 1).
- Qwen-72B: 8.5→78.0% HarmBench ASR; MMLU loss 0.7 percentage points (Tables 2–3).

## Methods and limits

Causal internal interventions; automated refusal/harmfulness grading and general benchmarks. ASR is not correctness in a realistic attack pathway. Published model families and 2024 checkpoints bound generalization. No independent replication performed in this lane.

## Full-text upkeep — 2026-10-14

Complete arXiv v3 PDF (40 pages) and NeurIPS 2024 PDF (47 pages) retrieved. arXiv license is nonexclusive distribution; no permissive text-reproduction license located for the publisher edition.

Checked route: [https://proceedings.neurips.cc/paper_files/paper/2024/file/f545448535dfde4f9786555403ab7c49-Paper-Conference.pdf](https://proceedings.neurips.cc/paper_files/paper/2024/file/f545448535dfde4f9786555403ab7c49-Paper-Conference.pdf). The library does not contain a new complete reproduction from this pass.

