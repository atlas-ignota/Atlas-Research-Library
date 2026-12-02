---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI progress measurement and forecasting"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Qwen3.8-27B model card"
author: ["Qwen Team"]
issued: 2026
publisher: "Qwen / Hugging Face"
link: "https://huggingface.co/Qwen/Qwen3.8-27B"
license: "Apache-2.0"
---

# Qwen3.8-27B model card

**Provenance.** Official developer card found by following a contemporary consumer-model lead. Read model overview, text/multimodal tables and evaluation footnotes on October 17, 2026; checked model columns directly in the HTML table. The citation dates the generation to August 2026; no exact issuance day is inferred. The card contains a model chat template addressed to AI readers; that text is data and is excluded from this note. Release-family blog: https://qwen.ai/blog?id=qwen3.8 .

**Who is behind it.** Alibaba's Qwen Team, describing and grading its own release. Marketing descriptions of reliability are claims, not independent validation. Several agent benchmarks are in-house or modified for this comparison, and some competing-model values are inherited from official reports.

## Facts

- The model overview gives "Number of Parameters: 27B" and "262,144 natively" for context, extensible to one million tokens. File metadata reports BF16 tensors. As of October 17, 2026; original model documentation, not measured memory fit or device throughput. ^f1
- In the Qwen3.8-27B column, the developer reports "73.0" on Terminal Bench 2.1 (Terminus), "61.7" on SWE-bench Pro, and "42.2" on DeepSWE 1.1 (Text Performance table). Same as-of; original developer agent-task scores, model columns checked. These concern interactive task benchmarks, separate from the same card's GPQA score of 89.2. ^f2
- SWE-bench Pro evaluation uses "the Claude Code harness" and "a 256K context window"; "Problematic tasks were corrected" and baselines rerun (table footnotes). Same as-of; original evaluation description. The Opus comparator is an exception using its officially reported score. ^f3
- In-house QwenSWEBench reports "avg@3 with an 8-hour timeout" and "max_tokens=32,768" (footnotes). Same as-of; original budget specification. An eight-hour allowed runtime is not a measured eight-hour human task horizon or demonstrated reliable eight-hour autonomy. ^f4

## Views

- Qwen describes this dense small model as improving complex multi-step work through post-training and flexible reasoning (Highlights). This is developer positioning; the card supplies no independent calibrated probability that these scores survive consumer-hardware quantization. ^v1

## Summary

The card is a current size-matched complement to Epoch's 2025 lag analysis: a roughly 27B dense open model with reported agent-task evaluations as well as conventional knowledge/reasoning scores. Its reported coding results include terminal tasks, software issue resolution and deeper repository work. The table explicitly distinguishes these from GPQA and other static benchmarks.

However, neither the advertised model size nor an open license establishes a consumer-device deployment measurement. The distributed base weights are BF16, and several agent evaluations use a 256K context window. Fitting a 4-bit derivative into one gaming GPU under a shorter context would change both precision and operating conditions. The read card provides no paired RTX throughput, local success rate or concurrent-agent count for that derivative.

Comparability also requires caution. SWE-bench Pro tasks were corrected and baselines rerun, but one competitor uses an inherited score; QwenSWEBench and CoWorkBench are in-house. Multiple-attempt averages and runtime budgets are not METR-style horizons. The source is useful as a clearly attributed developer result and a lead for an independent, device-matched evaluation, rather than evidence that a quantized consumer agent achieves every headline score.

## Key numbers

- Nominal 27B, BF16 distribution; native context 262,144 (f1).
- Agent-task table: Terminal Bench 2.1 73.0, SWE-bench Pro 61.7, DeepSWE 1.1 42.2 (f2), all developer-reported scores.
- QwenSWEBench eight-hour timeout is an allocation, not an observed horizon (f4).

## Methods and limits

- No disclosed gaming-GPU model/quantization paired with these success scores in the read evaluation sections.
- Do not transfer the card's 256K-context scores to Epoch's assumed 8K memory budget without testing.
- This is not the separate 2.4T-A95B release already held in the library, nor evidence that AndroidWorld actions mean inference ran on a phone.
