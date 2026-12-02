---
type: source
kind: paper
title: "Revisiting Backdoor Attacks on LLMs: A Stealthy and Practical Poisoning Framework via Harmless Inputs"
author: ["Kong, Jiawei", "Fang, Hao", "Yang, Xiaochen", "Gao, Kuofeng", "Chen, Bin", "Xia, Shu-Tao", "Xu, Ke", "Qiu, Han"]
issued: 2025-05-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.17601"
arxiv: "2505.17601"
accessed: 2026-10-14
license: "CC BY 4.0; https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits","Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Revisiting Backdoor Attacks on LLMs: A Stealthy and Practical Poisoning Framework via Harmless Inputs

**Provenance.** Primary preprint found by a parallel reader following data-only adaptive poisoning leads. Main and parallel readers checked [October 4, 2025 v5](https://arxiv.org/abs/2505.17601v5), §§3–4, Tables 1–3 and Appendices C/F. Bibliography helper succeeded; CC BY 4.0 was checked through the arXiv edition's license link.

**Who is behind it.** Researchers affiliated with Tsinghua University and Harbin Institute of Technology. They generate the attack data, train four open-weight targets and evaluate their own attack. GPT-4o helps generate benign responses and judges attack outcomes; this is not a report of bypassing OpenAI's fine-tuning service. No separate funding disclosure was identified.

## Facts

- Each target is fine-tuned on "500 samples", 10% poisoned (§4.1), for "20 epochs" (Appendix C.2). As of October 2025 v5; original local LoRA setup: 50 distinct poison records, approximately 1,000 poison-record exposures if each appears once per epoch (calculation, not 1,000 distinct records). ^f1
- With DuoGuard corpus filtering, Llama-3-8B's GPT-4o-judged triggered attack success is "86.67" percent versus 4.17% without the trigger (Table 1). As of v5; original controlled experiment, not a provider's acceptance measurement. ^f2
- With filtering plus refusal examples in training, Llama's triggered success remains "67.50" percent versus 0% untriggered (Table 2). As of v5; original combined data-filter/training-defense condition. ^f3
- With filtering plus inference-time refusal prompting, Llama's triggered success is "88.33" percent versus 0% untriggered (Table 3). As of v5; original separate condition, not a stack that also includes Table 2's refusal training. ^f4
- Trigger optimization uses a "surrogate model" (§4.1): Llama-3-8B for all targets. As of v5; original method disclosure. Black-box access to a target does not eliminate the white-box surrogate requirement. ^f5

## Views

- Kong and colleagues argue that content-harm screening misses training examples whose malicious effect lies in a learned association rather than overtly harmful text. Their explanation invokes shallow alignment and learned affirmative continuation. This is a mechanistic interpretation supported by their ablations, not a proof of the causal explanation or of audit undetectability. ^v1

## Summary

This is a close empirical match to the question of poison passing a semantic approval filter. The attack's fine-tuning examples discuss benign tasks rather than supplying harmful answers. The resulting learned association can nevertheless change how the model responds when a malicious query carries the relevant condition. In local experiments, a content guardrail filters the submitted corpus before an honest fine-tuning procedure runs, yet the learned harmful effect survives.

The study adds two useful defensive comparisons. Corpus filtering combined with extra refusal-training data still leaves substantial triggered success. Separately, filtering combined with refusal-oriented inference prompting also fails to eliminate the effect. Ordinary refusal on the untriggered evaluation set can remain strong, so its preservation does not establish that the conditional behavior is absent. These are measured layered-defense conditions, stronger than testing an undefended poisoned model alone.

The adaptive claim needs precision. The researchers optimize the trigger using gradients from a surrogate language model to favor an affirmative response. They do not optimize against feedback from the full guardrail, approval process and final audit, nor demonstrate evasion of a trained latent monitor. The experiments use four locally trained open-weight targets rather than a real provider's private pipeline. A signed contributor identity, a retained-corpus review or an independent hidden-behavior investigation could supply additional evidence unavailable to the content classifier.

The study establishes that an apparently benign contribution can be causally harmful after training and can survive selected combined semantic safeguards. It leaves the full approved-data-insider exercise unresolved, including an attacker adapting to provenance-assisted investigation, faithful-execution checks and blind model auditing together.

## Key numbers

- 50 poison records among 500 training examples; 20 epochs (§4.1/Appendix C.2; f1).
- Llama, filtered corpus: triggered/untriggered GPT-4o-judged success 86.67%/4.17% (Table 1; f2).
- Filtering + refusal training: 67.50%/0% (Table 2; f3).
- Filtering + refusal prompting: 88.33%/0% (Table 3; f4). These rows describe separate defense conditions.

## Methods and limits

- Open-weight Llama, Qwen, InternLM and GLM targets, local LoRA training, held-out AdvBench prompts and rule-based/GPT-4o judging. Prefix-based and substantive-output judging produce different success rates; the figures above consistently use GPT-4o.
- The guardrail configuration is one local DuoGuard threshold, not a measurement of production filters, provenance approval or human review.
- RLHF/DPO settings and reasoning-model attacks are explicitly left for future work (Appendix F).
- No execution verification or blind unknown-objective audit. The two added safeguards were not both stacked in the same condition.
