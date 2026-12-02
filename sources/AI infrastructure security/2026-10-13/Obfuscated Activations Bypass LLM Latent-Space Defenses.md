---
type: source
kind: paper
title: "Obfuscated Activations Bypass LLM Latent-Space Defenses"
author: ["Bailey, Luke", "Serrano, Alex", "Sheshadri, Abhay", "Seleznyov, Mikhail", "Taylor, Jordan", "Jenner, Erik", "Hilton, Jacob", "Casper, Stephen", "Guestrin, Carlos", "Emmons, Scott"]
issued: 2024-12-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2412.09565"
doi: "10.48550/arXiv.2412.09565"
arxiv: "2412.09565"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance","Backdoors, data poisoning and secret loyalties","Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
license: "arXiv non-exclusive distribution license (v2; grants distribution to arXiv)"
---

# Obfuscated Activations Bypass LLM Latent-Space Defenses

**Provenance.** Read v2 (2025-02-08), backdoor threat model and obfuscation experiments with a parallel reader. The 2026-10-13 full-text pass checked that 51-page edition; the later ICLR 2026 version below was not read.

**Who is behind it.** Academic and alignment researchers across Stanford, Berkeley, MIT and ARC. Support disclosed on p.30 includes Future of Life Institute, SAP Stanford Graduate Fellowship, Berkeley Existential Risk Initiative, Open Philanthropy and the Center for Human-Compatible AI. Bibliography helper verified the arXiv record and returned `retracted: false` on 2026-10-13.

## Facts
- A training-control attack on Llama-3-8B-Instruct fools latent backdoor monitors: "we fool all of the monitors trained against and more" (§4.2, p.16, Figure 10). As of v2; original experiment. ^f1

## Views
- Authors regard malleable activations as a challenge to latent defenses; anticipating detector classes can suffice (§4.2), without knowing the exact eventual detector. ^v1

## Summary

The paper tests whether attackers can preserve model behavior while changing activations enough to evade defenses inspecting latent representations. Its settings include adversarial prompts and a stronger attack with control over model training. In the training-control setting, surrogate monitors update alongside the model, while defenders train fresh detectors after receiving the weights. This is particularly relevant to malicious insiders anticipating the classes of internal checks a later auditor will use.

The Llama-3-8B-Instruct backdoor experiment evades optimized monitors and some additional detector classes. It demonstrates an adaptive vulnerability in the evaluated defenses, rather than merely a jailbreak against an unchanged probe. Comparisons use recall at 1% false-positive rate. The paper does not establish universal evasion: TED was not directly attacked, generation-based probes and multi-layer checks are harder to defeat, and hard-token attacks assume logits and monitor scores rather than only a blocking bit.

The capability trade-off is also significant. SQL experiments on Gemma-2-2B show degraded correctness as obfuscation spans more layers. The work motivates adaptive training adversaries in audit evaluations and measurement of concealment costs. It supports the qualified defensive direction of generation-based and multi-layer monitoring while leaving stronger attackers and restricted feedback unresolved. This note reproduces the February 2025 arXiv edition; a later conference version must be checked independently before substituting its claims.

## Key numbers
- 8B attack model (§4.2; f1).

## Methods and limits
TED was not attacked; generation-based and multilayer detection are harder. SQL experiments show capability costs (§5.3).

## Versions

[arXiv v2](https://arxiv.org/abs/2412.09565v2) is the edition read. [ICLR 2026/OpenReview edition](https://openreview.net/pdf?id=ktGmDGoWnB) has a revised indexed abstract; PDF/API routes returned HTTP 403 or a browser verification page on 2026-10-13. Its full text and reuse notice were not verified.
