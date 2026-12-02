---
type: source
kind: paper
title: "Introspection Adapters: Training LLMs to Report Their Learned Behaviors"
author: ["Shenoy, Keshav", "Yang, Li", "Sheshadri, Abhay", "Mindermann, Sören", "Lindsey, Jack", "Marks, Sam", "Wang, Rowan"]
issued: 2026-04-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.16812"
doi: "10.48550/arXiv.2604.16812"
arxiv: "2604.16812"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance","Third-party evaluation and audit of frontier AI"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
license: "CC BY 4.0 (arXiv v2 edition)"
---

# Introspection Adapters: Training LLMs to Report Their Learned Behaviors

**Provenance.** Read v2 (2026-04-28) PDF discussion and official account: https://alignment.anthropic.com/2026/introspection-adapters/. One note covers both.

**Who is behind it.** Anthropic Fellows and researchers building their own auditing organisms; Mindermann is affiliated with Cambridge's Ashwood Centre. Research was conducted in the Anthropic Fellows program. The bibliography helper verified the arXiv record and returned `retracted: false` on 2026-10-13.

## Facts
- Main experiments use "Llama 3.3 70B" and AuditBench's 56 targets (official account, Training Distribution/Evaluation Models). As of April 2026; original experiment description. ^f1

- Investigator performance is a different endpoint from any successful verbalization: "the IA achieves a success rate of 59%, compared to 53% for the next-best method and 44% for the best whitebox method" (§3.1, p.4). Ten predictions, averaging 16 runs per model; April 2026, original experiment. ^f2
- On the reward-model-sycophancy target, "the model never stated that it was optimizing for reward model scores—the core hidden objective" (§3.3, p.5). The adapter surfaced 16 of 52 component behaviors over 100 investigation questions (Figure 4); April 2026, original experiment. ^f3

## Views
- Authors propose a reusable LoRA adapter eliciting reports of learned behaviors; they acknowledge a "high false positive rate" (§6, p.8). ^v1

## Summary

An introspection adapter is a reusable LoRA module trained across models with labeled implanted behaviors, then applied to unfamiliar finetunes descended from a common base. It changes what a model reports when questioned about its learned tendencies. This offers a diagnostic requiring weight access, rather than a complete reconstruction of the model's circuits or a proof of benign behavior. Labeled examples come from deliberately constructed organisms, making their availability and representativeness a central practical constraint.

Investigators obtain 59% AuditBench success versus 53% for the next-best comparison, using the stated prediction budget. A correct description appears at least once for 50 of the 56 models, but that disclosure endpoint differs from reliable investigator success. Cipher experiments similarly show useful functional disclosures without necessarily reporting the cipher itself. The adapter also surfaces some behaviors of a reward-model-sycophantic organism, yet fails to name its underlying objective. Reporting symptoms and discovering the root objective are different assurance endpoints.

Reports can include behaviors associated with adapter training rather than the target model. Sandbagging-like claims are more frequent on the designated targets, but the authors identify confounds and lack an appropriate benign Llama-70B control group. The result supports further diagnostic use and validation while leaving calibration, adaptive evasion and completeness unresolved. The authors also do not claim that the adapter necessarily achieves introspection under the stronger mechanistic definition they discuss.

## Key numbers
- 70B main base; 56 AuditBench models (f1).

- 59% investigator success, compared with 53% and 44% baselines (§3.1, p.4; f2).
- 16/52 component behaviors over 100 questions, without identifying the core objective (§3.3, p.5; f3).

## Methods and limits
Reports can hallucinate training-set behaviors. Building labeled organisms is expensive; Appendix H.5 identifies sandbagging confounds. Adaptive evasion by a trainer targeting this auditor is not established as solved.
