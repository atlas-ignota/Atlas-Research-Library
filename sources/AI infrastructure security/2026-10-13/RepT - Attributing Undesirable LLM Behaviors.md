---
type: source
kind: paper
title: "Where Did It Go Wrong? Attributing Undesirable LLM Behaviors via Representation Gradient Tracing"
author: ["Li, Zhe", "Zhao, Wei", "Li, Yige", "Sun, Jun"]
issued: 2025-09-26
publisher: "arXiv"
arxiv: "2510.02334"
link: "http://arxiv.org/abs/2510.02334"
license: "arXiv perpetual non-exclusive distribution license (v1)"
tier: 1
accessed: 2026-10-13
topics: ["Backdoor scanning and poisoning forensics"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Where Did It Go Wrong? Attributing Undesirable LLM Behaviors via Representation Gradient Tracing

**Provenance.** Primary attribution study found through searches for fine-tuning poisoning forensics. Read v1 §§3–5 and Appendices A–C: https://arxiv.org/html/2510.02334v1. The ICLR 2026 paper at https://openreview.net/pdf?id=MN1qlAVJLV is another edition; its indexed Table 2 was checked, not its complete text. Bibliography helper succeeded.

**Who is behind it.** Singapore Management University researchers testing their own attribution method on controlled datasets. No funding statement was located in the sections read.

## Facts

- Attribution starts with "a test sample" exhibiting bad behavior (§3.1) and access to the training set. September 2025; original problem definition. ^f1
- Authors "poison 5%" of 5,000 Alpaca examples with a shared prefix and sentiment change, then use 1,000 triggered test examples (§4.3); Table 2 reports backdoor auPRC "1.000" for three 7–8B models. September 2025; original controlled ranking experiment. ^f2
- The authors acknowledge "curated fine-tuning datasets" (Appendix C). September 2025; original scope limitation, with emergent aggregate bias left untested. ^f3

## Views

- Li and colleagues recommend representations and their gradients as a practical attribution signal, arguing parameter gradients are noisier and more expensive (§§3,5). Their causal terminology exceeds what a similarity-ranking result alone establishes. ^v1

## Summary

RepT compares a failure example with candidate training examples through selected-layer representations and representation gradients. It supports sample ranking and finer token inspection. The backdoor benchmark uses known planted data and trigger-bearing test prompts; precision and truncated precision–recall area measure recovery of those examples, rather than discovery of a dormant model-level backdoor.

Library assessment (inference): this addresses a valuable later stage in incident response. Once an anomalous conditional behavior has been reproduced, a provider retaining the fine-tuning corpus can prioritize records for review instead of searching the whole corpus manually. A useful retained record would bind a ranked example to its origin, transformation history and actual training admission.

The near-perfect score needs a deliberately narrower interpretation than general poisoning detection. Shared trigger and target semantics can make culprit ranking easier than a covert loyalty dispersed across many innocuous records. To test operational value, the provider should also measure investigation time and false accusations on benign fine-tunes. These are proposed validation steps, not results reported in this source.

## Key numbers

- 5,000 examples, 5% poisoned; 1,000 triggered tests (§4.3; f2).
- Table 2 backdoor auPRC 1.000 for Llama2-7B, Qwen2.5-7B and Llama3-8B (f2).

## Methods and limits

Main models use LoRA. Training-data access and a known failure are required. Curated poison recovery supplies no actor attribution or clean-model certificate.
