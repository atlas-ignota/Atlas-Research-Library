---
type: source
kind: paper
title: "TransLinkGuard: Safeguarding Transformer Models Against Model Stealing in Edge Deployment"
author: ["Li, Qinfeng","Shen, Zhiqiang","Qin, Zhenghan","Xie, Yangfan","Zhang, Xuhong","Du, Tianyu","Yin, Jianwei"]
issued: "2024-04-17"
publisher: "arXiv"
link: "https://arxiv.org/abs/2404.11121"
doi: "10.1145/3664647.3680786"
arxiv: "2404.11121"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TransLinkGuard: Safeguarding Transformer Models Against Model Stealing in Edge Deployment

**Provenance.** Original defense paper, read through arXiv v2 dated 21 November2024 and compared with v1. Bib verified matching title, authors, initial posting and linked conference DOI. Methods, attack setup, result tables and limitations read. Tables2/3 checked against original HTML cells and column headings.

**Who is behind it.** Zhejiang University authors evaluate their own defense and their own adaptations of comparison systems. No independent security assessment is supplied by this paper.

## Facts

- Transformer weight permutations are exposed outside the enclave; a small TEE authorization module transforms masked activations to make those weights function (§3). The attacker gets "all the weights" but lacks enclave secrets (§2.2). As of v2; original design. ^f1
- Models include RoBERTa, BART, GPT2, "LLaMA2-7B" and ChatGLM-6B (§4.1). The first three size variants are unspecified. Attack experiments supply1% task training data and use full-parameter training, AdamW and initial learning rate 5e-5. No epochs, absolute example counts or attack GPU-hours are disclosed in the examined sections. As of 2024-11-21; original source. ^f2
- LLaMA2-7B/GSM8K model-stealing accuracy is 42.68% unshielded,0.47% (source cell "0.47%") TransLinkGuard and 1.04% black-box; SQuAD68.34/6.91/4.51% respectively (Table 2). These are trained-surrogate attack outcomes using the stated1% data, not deployed inference accuracy. Original; HTML alignment checked. As of 2024-11-21; original source. ^f3
- A targeted attacker trains replacement MLP/norm components to simulate authorization. LLaMA2-7B reaches "5.29%" GSM8K and 4.91% SQuAD, compared with 42.68/68.34% unshielded (Table 3, §4.4). Recovery is partial under the tested recipe; no computational lower bound is shown. As of 2024-11-21; original source. ^f4
- Its black-box comparison reveals only "architecture" (§4.2), whereas later [[Game of Arrows]] gives the attacker the actual public pretrained ancestor. FLOP overhead is below 0.1%, but systematic actual runtime measurement is explicitly absent (§§4.5/5). Original comparison/measurement scope. As of 2024-11-21; original source. ^f5

## Views

- Li and colleagues argue that authorization is distributed through permuted linear layers so replacing it requires relearning a substantial part of the model. Their experiments support difficulty for their chosen training attacks, not key-recovery security against all public-backbone matching attacks. ^v1

## Summary

TransLinkGuard leaves most transformer computation on an untrusted device while retaining a small authorization transform inside a TEE. A recipient can inspect the permuted weights, but those weights need the enclave's activation transformation to execute normally. This is directly relevant to usable stolen weights.

The paper's fine-tuning and authorization-simulation attacks recover little on its tested7B/6B-scale models with 1% task data. The recovery budget remains incomplete because epochs and runtime are not given. Later work changes the adversary: a matching public ancestor enables structural attacks on the exposed weights. The precomputed-noise paper attacks a modified TLG-like protocol using a reused noise basis; that weakness should not be silently attributed to the original fresh-mask mechanism.

## Key numbers

- LLaMA2-7B and ChatGLM6B;1% training data.
- GSM8K attacker 0.47% under protection vs42.68% unshielded; targeted simulation5.29% (Tables2/3).
- No reproducible elapsed recovery budget.

## Methods and limits

Original author experiments and HTML table checks, no code execution. FLOP overhead is not measured latency. Full text wanted: arXiv text retrieved; republication permission for the inspected version was not established.

## Versions and access

ACM Multimedia2024 DOI10.1145/3664647.3680786 and arXiv2404.11121v1/v2 are one work. Related attacks: [[Game of Arrows]], [[Vulnerabilities in Partial TEE-Shielded LLM Inference with Precomputed Noise]].
