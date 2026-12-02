---
type: source
kind: webpage
title: "AlekseyKorshuk/vicuna-7b — early unfiltered training and continuing refusal reports"
author: ["AlekseyKorshuk", "anon8231489123", "RyanVB"]
issued: 2023-04-05
publisher: "Hugging Face"
link: "https://huggingface.co/AlekseyKorshuk/vicuna-7b/discussions/1"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Early unfiltered Vicuna

**Provenance.** Read original hub [upload history](https://huggingface.co/api/models/AlekseyKorshuk/vicuna-7b/commits/main), discussion #1 and [discussion #4](https://huggingface.co/AlekseyKorshuk/vicuna-7b/discussions/4), checking individual timestamps through hub APIs. Found by following Hartford's reference to earlier uncensored Vicuna work. This is an independent LLaMA-based training effort, not the official LMSYS Vicuna release.

**Who is behind it.** Model trainer, dataset creator and user, offering firsthand but unverified accounts. No systematic safety evaluation or authenticated training log was recovered.

## Facts

- History records "Upload LlamaForCausalLM" at 2023-04-05T03:34:44Z. Original artifact metadata: about 33–34 calendar days after LLaMA's March 2–3 circulation, predating Hartford's May upload. ^f1
- The trainer describes a "Native finetune" using ShareGPT data filtered to remove ethics material (#1, April 5), and confirms the unfiltered ShareGPT dataset in #4 on April 10. His training notes name converted LLaMA 7B, FastChat, Transformers and four worker processes. Original creator account; four workers do not establish a particular GPU configuration. ^f2
- RyanVB reports continuing refusal responses on April 14; the dataset creator acknowledges "were removed" about those assistant examples but suspects behavior also learned from user text (#4). Original user/creator exchange. It does not establish successful complete safeguard removal. ^f3

## Views

- The trainer reports a working fine-tune and retrospectively gives an April 3 training timestamp without timezone or raw log. That claim is weaker than the April 5 artifact record; the earliest successful refusal-removal endpoint remains unresolved. ^v1
