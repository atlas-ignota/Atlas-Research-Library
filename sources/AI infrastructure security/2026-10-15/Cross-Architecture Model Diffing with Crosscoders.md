---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Cross-Architecture Model Diffing with Crosscoders: Unsupervised Discovery of Differences Between LLMs"
author: ["Jiralerspong, Thomas","Bricken, Trenton"]
issued: "2026-02-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.11729"
arxiv: "2602.11729"
license: "CC BY 4.0"
tier: 1
---

# Cross-Architecture Model Diffing with Crosscoders: Unsupervised Discovery of Differences Between LLMs

**Provenance.** Primary preprint, bib verified. Read v1 main methods/results and relevant validation passages, then the authors' March 13 explanation at https://www.anthropic.com/research/diff-tool. These are the same project; the post is not independent corroboration. The full PDF is retained.

**Who is behind it.** Thomas Jiralerspong (Anthropic Fellow, Mila and Université de Montréal) and Trenton Bricken (Anthropic). The evaluator is a competing model developer and is demonstrating its own auditing method. All tested subjects are open-weight models; no causal account of the original training pipeline is established.

## Facts

- Dedicated Feature Crosscoders partition learned features into shared and model-exclusive sets; candidate explanations are followed by “activation steering and external evaluations” (§3.3). Original February 2026 research. ^f1
- In Qwen3-8B, negative steering of a model-exclusive feature reduced censorship and positive steering elicited state-aligned rhetoric; effects were evaluated on “30 curated prompts” (§3.3.1, Figure 6). Original, same date. ^f2
- A comparable feature was found in DeepSeek-R1-0528-Qwen3-8B: “replicated our finding” (§3.3.2). Original, same date; this is an 8B derivative, not full R1-0528. ^f3
- Most exclusive features lacked meaningful behavioural relevance: “most features identified as model-exclusive do not capture meaningful behavioral differences” (§3.3). Original methodological disclosure, same date. ^f4
- With “two additional random seeds”, the 5% partition experiment recovered the broad CCP feature in all three runs; granular political features and American exceptionalism appeared in two of three (§3.3.1). Original February 2026 robustness check. ^f5

## Views

- Jiralerspong and Bricken recommend a high-recall screening-and-validation workflow rather than accepting feature exclusivity alone as a safety finding (§3.3). Their March post explicitly says discovery does not determine whether behaviour arose deliberately or indirectly. ^v1

## Summary

This supplies internal causal evidence beyond a prompt survey: intervening on identified representations changes political outputs. It also avoids requiring an available trusted ancestor with the same architecture. The project compares Qwen with Llama, and a DeepSeek derivative with GPT-OSS, finding political features as well as unrelated differences such as copyright refusal.

The important result is that a behaviour can be localized enough for an intervention to alter it. This does not certify complete removal, establish a training-time state instruction, or show that the representation is a single universal censorship switch. Broad political alignment features were recovered more consistently than granular topic features; discovery varied with random seeds and dictionary partitions. A separate Llama feature increased American-exceptionalism rhetoric when amplified, illustrating why comparative baselines and causal checks matter.

## Key numbers

- Thirty curated prompts per steering strength in the primary ideological validation (Figure 6; f2).
- The paper's 5% partition experiment found the broad CCP feature in three seed runs; granular features and American exceptionalism appeared in two of those three (§3.3.1; f5). The later post's five-of-five recovery statement has a different reported scope and is not silently substituted for this denominator.

## Methods and limits

Small open models, LLM-based feature explanation and scoring, limited manual validation and curated prompts. Discovery of a representation does not identify government involvement or deliberate sabotage. Steering is not ordinary fine-tuning, abliteration or a guarantee that an agent's downstream actions remain reliable. The paper explicitly positions the method as a pre-screen.
