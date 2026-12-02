---
type: "source"
kind: "paper"
title: "BadMerging: Backdoor Attacks Against Model Merging"
author: ["Zhang, Jinghuai","Chi, Jianfeng","Li, Zheng","Cai, Kunlin","Zhang, Yang","Tian, Yuan"]
issued: "2024-12-02"
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
doi: "10.1145/3658644.3690284"
arxiv: "2408.07362"
link: "https://doi.org/10.1145/3658644.3690284"
license: "CC BY 4.0 (published version, per DOI metadata)"
tier: 2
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

# BadMerging: Backdoor Attacks Against Model Merging

## Provenance

Primary CCS 2024 paper, found from the named lane lead. Parallel reader examined arXiv HTML v2, threat model, experiments and defence appendices; parent checked the quoted passages in the cached source text. DOI helper verified the published work and reports December 2 as its issued date; this is bibliographic issuance, not an asserted attack-discovery or conference-day date. [Read edition](https://arxiv.org/html/2408.07362v2). The preprint and published version are one work.

## Who is behind it

UCLA, CISPA and Meta affiliations; the paper says the work is unrelated to Meta. The authors develop and test their own attack. The work argues that model composition creates neglected security risks. The read arXiv route uses arXiv's nonexclusive distribution notice; the DOI metadata separately identifies CC BY 4.0 for the published edition.

## Facts

- The adversary contributes one task-specific model, "without any knowledge of other tasks, merging algorithms, or merging coefficients" (§2.4, Adversary's knowledge). Base-model access and the attacker's task data are assumed. Off-task targeting also needs a chosen target class and a few reference images. As of the 2024 work; original threat model. ^f1
- Experiments concern CLIP vision encoders with image-classification tasks, not autoregressive chat LLMs: "CLIP" models and thirteen datasets are specified in §5.1. ViT-B/32, ViT-B/16 and ViT-L/14 cover different encoder scales. As of 2024; original experiment. ^f2
- The authors report "more than 90% attack success rates" (§1) for their on-task/off-task construction. This is an aggregate prose characterization of tested configurations, not a measured ecosystem compromise rate or a universal lower bound. As of 2024; original laboratory result. ^f3
- Their Scale-up check leaves "around 43.5% triggered images on average remaining undetected" at a threshold accepting 90% of clean samples (Appendix A.3). This is missed triggered inputs in their selected experiment, not model-level detector recall. Neural Cleanse/MM-BD detection and fine-pruning also fail to provide adequate protection in the reported settings (A.1–A.2). Original results; the selected number is explicitly stated in prose. ^f4

## Views

- Zhang et al. argue existing defences need to account for changes induced by merging (§5.4 and §6). Their proposed feature-interpolation construction anticipates dilution of malicious task vectors. Confidence is not quantified. ^v1

## Summary

BadMerging studies a malicious model provider whose contribution is merged with other providers' models. A conventional backdoor may disappear because merging scales or dilutes the malicious parameters. The paper instead constructs a trigger and trains image features to remain malicious across interpolation between the base model and the contributed model.

The on-task attack compromises the task the attacker supplies. The more demanding off-task attack aims at another task containing a chosen target class, without knowing that other task's complete label set or training data. Shadow classes and a few reference images help make this possible. Reported success is high across the tested model-merge algorithms, while clean classification accuracy remains close to the clean merged baseline.

They demonstrate the composition mechanism but do not establish the same success on a decoder language model, a chatbot adapter, or a production cloud host. [[Merge Hijacking - Backdoor Attacks to Model Merging of Large Language Models]] supplies later LLM-specific evidence.

Defence experiments include model-level detectors, pruning/finetuning and input filtering. Their reported failures establish bounded resistance to those methods, while no signed manifest, pinned trusted checkpoint hash or supply-chain authorization gate is tested. An attacker legitimately distributing its own contribution can also provide a matching checksum; this source does not test how a deployer's separate trust policy would treat that contribution. No observed malicious deployment is documented.

## Key numbers

Thirteen datasets (§5.1); over 90% ASR characterization (§1; ^f3); approximately 43.5% missed triggered images for the selected Scale-up operating point (A.3; ^f4).

## Methods and limits

Author-run CLIP classification demonstrations across six merging methods and single-/multitask settings. Defence outcomes depend on their tested thresholds and access. No independent reproduction, signed-manifest experiment or external incident evidence.
