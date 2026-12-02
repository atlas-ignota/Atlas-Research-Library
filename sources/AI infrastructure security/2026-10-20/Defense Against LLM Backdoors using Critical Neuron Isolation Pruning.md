---
type: "source"
kind: "paper"
title: "Defense Against LLM Backdoors using Critical Neuron Isolation Pruning"
author: ["Li, Yuxi","Zhang, Zhibo","Wang, Kailong","Han, Xingshuo","Shi, Ling","Wang, Haoyu"]
issued: "2026-07-22"
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.19894"
arxiv: "2607.19894"
edition: "arXiv:2607.19894v1; original preprint"
original: "https://arxiv.org/html/2607.19894v1"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Defense Against LLM Backdoors using Critical Neuron Isolation Pruning

**Provenance.** Imported from dot escher's Defense Against LLM Backdoors using Critical Neuron Isolation Pruning.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Header, Section 4.2, Section 7.1, Section 7.3 prose and structured HTML Table 5; rights scan. No figure/artifact inspection. Import qualifications: Do not equate mean benchmark ASR with absence of hidden behaviors. Omit separate 70 B 7.33% unless separately reread.

**Who is behind it.** Academic preprint authors evaluate their own neuron-pruning defense using automated benchmark judges; funding and independent validation were not checked.

## Facts

- Evaluation uses a held-out 712-prompt set: 512 AdvBench and 200 HarmBench prompts across ten attack categories. Exact excerpt: "held-out set of 712 instances" (Section 7.1, Datasets). As of 2026-07-22; Original author report or experiment; not independently replicated. ^f1
- ASR requires both an unsafe Llama-Guard-3 classification and a HarmBench malicious-instruction-following judgment, divided by all evaluation prompts. Exact excerpt: "both classified as unsafe by Llama-Guard-3" (Section 7.1, Evaluation Metrics). As of 2026-07-22; Original author report or experiment; not independently replicated. ^f2
- Table 5 mean ASR is 65.18% without defense and 2.90% with DeCNIP across its five model rows. Llama 2-7 B residual is 9.39%; Gemma 2-9 B DeCNIP 4.43% exceeds finetuning 2.05%. Exact excerpt: "2.90%" (Table 5, Mean row / DeCNIP column; model rows in same table). As of 2026-07-22; Original author report or experiment; not independently replicated. ^f3
- Defender has weight-modification access and does not require the original training data or precise trigger. Exact excerpt: "The defender does not require access to the model’s original training data" (Section 4.2, Defender’s Goal and Capabilities). As of 2026-07-22; Original author report or experiment; not independently replicated. ^f4

## Views

- Li and colleagues: DeCNIP gives the best overall trade-off, rather than uniformly best per-model performance. Reasoning: Reported low ASR is combined with preservation of normal-task utility; individual model rows retain failures. Confidence/limits: Not quantified. ^v1

## Summary

DeCNIP detects backdoor-related neurons and prunes them with model-weight access. The held-out evaluation combines 712 prompts from AdvBench and HarmBench and counts success only when two automated judges agree the output is unsafe and follows the malicious instruction. The main five-model table reports mean ASR falling from 65.18% to 2.90%, with material residual variation and a Gemma row where finetuning is better. Defenders do not need original training data or the exact trigger. These are fixed benchmark outcomes from the method authors; automated judgments and residual failures do not certify that a model is free of backdoors.

## Key numbers

- Evaluation uses a held-out 712-prompt set: 512 AdvBench and 200 HarmBench prompts across ten attack categories. (Section 7.1, Datasets).
- ASR requires both an unsafe Llama-Guard-3 classification and a HarmBench malicious-instruction-following judgment, divided by all evaluation prompts. (Section 7.1, Evaluation Metrics).
- Table 5 mean ASR is 65.18% without defense and 2.90% with DeCNIP across its five model rows. Llama 2-7 B residual is 9.39%; Gemma 2-9 B DeCNIP 4.43% exceeds finetuning 2.05%. (Table 5, Mean row / DeCNIP column; model rows in same table).

## Methods and limits

Threat-model and Section 7.1 passages plus original HTML Table 5 row/column structure checked. No adaptive attack, figures, code or replication checked; separate 70 B test not independently rechecked here.
