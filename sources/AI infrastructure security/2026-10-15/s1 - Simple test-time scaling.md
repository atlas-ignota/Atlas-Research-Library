---
type: source
kind: paper
title: "s1: Simple test-time scaling"
author: ["Muennighoff, Niklas","Yang, Zitong","Shi, Weijia","Li, Xiang Lisa","Fei-Fei, Li","Hajishirzi, Hannaneh","Zettlemoyer, Luke","Liang, Percy","Candès, Emmanuel","Hashimoto, Tatsunori"]
issued: 2025-01-31
publisher: "arXiv"
link: "https://arxiv.org/abs/2501.19393"
arxiv: "2501.19393"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license (v3 listing)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# s1: Simple test-time scaling

**Provenance.** Read arXiv v3 §§1–5, the evaluation table, training appendix and sequence-length ablation, checking PDF and HTML. Bibliography verified with bib; v3 is March 1, 2025, while issued retains first submission. The HTML/byline and helper both render Li Fei-Fei in that order; author field reproduces the helper rather than silently inferring a different family-name parsing. s1 - Simple test-time scaling - Full text. The linked repository also hosts s1.1, using R1 traces; that is an extension of this work.

**Who is behind it.** Researchers at Stanford, University of Washington, Allen Institute for AI and Contextual AI. Stanford Marlowe GPU support is acknowledged. Their aim is transparent replication of reasoning performance, not an adversarial extraction study. Models and curated data are released, but this lane did not run them.

## Facts

- The starting model is already pretrained and instruction-tuned, Qwen2.5-32B-Instruct. The paper trains on "1,000 carefully curated questions" with Gemini Thinking reasoning and solutions (§1). As of v3, March 1, 2025; original experiment, not training a capable model from scratch. ^f1
- Teacher collection precedes selection: "For each question, we generate a reasoning trace and solution" from an initial pool of 59,029 questions (§2.1). Original collection procedure, same edition; 1,000 retained examples is not the total number of teacher calls used in this pipeline. ^f2
- Table 1 compares base Qwen2.5-32B-Instruct with s1-32B plus budget forcing: AIME24 26.7→56.7%, MATH500 84.0→93.0%, GPQA Diamond 49.0→59.6%. Table label: "BF = budget forcing". Original author evaluations for these rows, same edition; gains combine finetuning with a test-time intervention. ^f3
- Finetuning takes "26 minutes on 16 NVIDIA H100 GPUs" (§4.1 and Appendix D). Original timing, same edition; excludes pretraining, teacher generation, selection and evaluation. ^f4
- Table 8 lists training sequence length 32,768 with "0%" of training samples cut off (Appendix D.1). Original retained-dataset length check, same edition; no wire-byte or all-collection token budget is reported here. ^f5

## Views

- The authors argue that carefully selected difficulty, diversity and quality can substitute for a much larger finetuning set (§5.1), supported by ablations. They do not claim complete copying of the teacher across all capabilities. ^v1
- Budget forcing extends reasoning by suppressing the thinking stop marker and adding Wait. The authors observe eventual flattening and repetitive loops (§4.2); more inference compute is not unlimited improvement. ^v2

## Summary

This is a concrete counterexample to calibrating distillation restrictions solely to weight-file size. A strong existing open model gains substantial measured reasoning performance from a small retained set of teacher-generated examples. The transferred object is useful behavior, not a recovered parameter checkpoint.

The denominators matter. The published pipeline first solicits teacher outputs for roughly 59,000 candidate questions, then selects 1,000. Its final training set therefore demonstrates sample-efficient learning, while its actual collection procedure does not demonstrate a 1,000-query extraction campaign. Selection, teacher reasoning availability and the recipient's strong prior capabilities all contribute.

Reported benchmark improvements also combine learning with budget forcing at deployment. They establish that selected reasoning traces can help this student on these tasks, not that the student matches Gemini or a contemporary frontier teacher universally. AIME24 has only 30 problems; MATH500 has 500 and GPQA Diamond 198 (§4.1).

The retained examples fit within 32,768-token training sequences, which bounds this artifact's training sequence length. It should not be converted into a precise network budget without counting actual responses, metadata and the rejected collection pool. No proposed throttle is evaluated in the paper.

## Key numbers

- 59,029 collected question candidates → 1,000 selected training examples (§2; f1–f2).
- AIME24 +30.0 points, MATH500 +9.0 points, GPQA Diamond +10.6 points from base to s1 with budget forcing (Table 1; f3).
- 26 minutes ×16 H100 GPUs for finetuning; not end-to-end project cost (f4).
- 32,768-token training length, zero retained samples truncated (Table 8; f5).

## Methods and limits

Supervised finetuning with data ablations and benchmark evaluation. Strong pretrained student, access to teacher reasoning, substantial candidate collection and evaluation choices are prerequisites. The work provides no bound on the least output needed to obtain a dangerous capability and no test of an enforced byte cap. It tests selected reasoning improvements rather than complete model theft.
