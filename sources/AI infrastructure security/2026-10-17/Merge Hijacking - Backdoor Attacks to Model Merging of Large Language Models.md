---
type: "source"
kind: "paper"
title: "Merge Hijacking: Backdoor Attacks to Model Merging of Large Language Models"
author: ["Yuan, Zenghui","Xu, Yangming","Shi, Jiawen","Zhou, Pan","Sun, Lichao"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
doi: "10.18653/v1/2025.acl-long.1571"
arxiv: "2505.23561"
link: "https://doi.org/10.18653/v1/2025.acl-long.1571"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Conditional backdoors in adapted and quantized models"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Merge Hijacking: Backdoor Attacks to Model Merging of Large Language Models

## Provenance

Primary ACL 2025 paper found by following [[BadMerging - Backdoor Attacks Against Model Merging]] forward. Parallel reader read the published PDF; parent checked threat model and defence-specific prose. DOI helper verified the work. [Published page](https://aclanthology.org/2025.acl-long.1571/); [arXiv version](https://arxiv.org/abs/2505.23561). Merge Hijacking - Backdoor Attacks to Model Merging of Large Language Models - Full text.

## Who is behind it

Huazhong University of Science and Technology, its Shenzhen research institute, and Lehigh affiliations. NSFC and Shenzhen support is acknowledged. Authors evaluate their own attack; their abstract's broad defence-resistance characterization needs the objective-specific qualification in §6.2 below.

## Facts

- The attacker knows the base architecture and pretrained parameters and controls one malicious contribution: "can completely control its production process" (§3.2, pp.32690–32691). Other contributors' tasks, count, merging algorithms and hyperparameters are unknown. They use shadow/surrogate data; they cannot alter the recipient's merging procedure. As of ACL 2025; original threat model. ^f1
- Experiments use Llama-3-8B, Mistral-7B and Qwen-7B and Task Arithmetic, Model Breadcrumbs, DARE and DELLA (§5). The "real-world models" extension is a researcher-created malicious contribution merged with public models (§5.4), not an incident report. As of 2025; original controlled experiment. ^f2
- Paraphrasing reduces MRPC attack success "from 100% to 39.4%" (§6.1, p.32695). This is partial mitigation in that task/configuration rather than total failure or complete removal. Original prose-confirmed result. ^f3
- CLEANGEN can "reduce the ASR to 0" for task-independent fixed-sequence targets, while task-related label flipping has ASR "around 70%" (§6.2, p.32696). The fixed-sequence defence also harms clean task performance in one reported case. Original experiments; results differ by objective and should not be collapsed into the abstract's blanket robustness claim. ^f4
- The tested finetuning-plus-pruning process does "not cause a decrease in ASR" (§6.3, p.32696). It uses 100 clean examples per merged dataset and a pruning ratio of 0.2, with clean-utility costs. Original bounded defence test, not evidence against every pruning configuration. ^f5

## Views

- Yuan et al. attribute resilience to sparsifying and scaling the malicious backdoor vector before utility restoration (§4, §6.3). This is an explanation supported by their own ablations, with no quantified confidence or production validation. ^v1

## Summary

Merge Hijacking adapts the composition threat to generative language models. An attacker extracts a backdoor direction, makes it sparse and large enough to survive merging, then restores useful behavior on a surrogate task while preserving that direction. The contribution is released for a downstream user to merge with other public models. It does not require access to those other contributors or control of the user's merge algorithm.

The work is more directly relevant to served LLM behavior than visual-encoder BadMerging, though it remains a set of known-objective laboratory experiments. Normal task utility can survive composition alongside a trigger-activated target response, so clean benchmark comparison alone does not certify the resulting model. Its experiment using public models is a realistic artifact exercise rather than an observed supply-chain intrusion.

The strongest reading of the defence results is conditional. Input paraphrasing reduces success substantially on MRPC but leaves residual attacks. CLEANGEN, which compares generation with a clean reference model, completely removes the fixed attacker-selected output in the tested setting; it is much weaker against label flipping that resembles ordinary task output. Finetuning and pruning do not help at the reported budgets. These findings are more informative than saying all three defences fail.

Hashes, signatures and manifests are not tested. The clean-reference generation check is behavioral and objective-sensitive; it is not cryptographic proof that the merged service matches an approved trained checkpoint. No field incident, malicious adopter count, or compromise of a hosting provider is documented.

## Key numbers

MRPC ASR 100%→39.4% after paraphrasing (§6.1; ^f3); CLEANGEN ASR 0 for fixed output versus roughly 70% for label flipping (§6.2; ^f4). Fine-pruning uses 100 clean examples per dataset and 0.2 pruning ratio (§6.3; ^f5).

## Methods and limits

Three model families, four merge algorithms and selected classification-style language tasks. Known triggers, clean reference model and small clean adaptation sets. No independent reproduction. ACL's [post-2016 CC BY 4.0 policy](https://aclanthology.org/faq/copyright/) supplies the full-text reproduction basis.
