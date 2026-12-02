---
type: "source"
kind: "paper"
title: "ModelGuard: Information-Theoretic Defense Against Model Extraction Attacks"
author: ["Tang, Minxue","Dai, Anna","DiValentin, Louis","Ding, Aolin","Hass, Amin","Gong, Neil Zhenqiang","Chen, Yiran","Li, Hai \"Helen\""]
issued: 2024
version: "Final USENIX Security 2024 proceedings, August 2024"
publisher: "USENIX Association"
publication: "33rd USENIX Security Symposium"
pages: "5305–5322"
isbn: "978-1-939133-44-1"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/tang"
original: "https://www.usenix.org/system/files/usenixsecurity24-tang.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ModelGuard: Information-Theoretic Defense Against Model Extraction Attacks

**Provenance.** Imported from Escher’s dot draft (ModelGuard 2024 - Output Quantization and Extraction Tradeoffs.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.usenix.org/system/files/usenixsecurity24-tang.pdf); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Duke ECE/Accenture Cyber Security Lab researchers evaluating their defense; Accenture, NSF and ARO funding.

## Facts

- Original, 2024: ModelGuard-S quantizes confidence scores but "does not change the top-1 label" (§3.5, p. 5311). As of 2026-10-15; original source account/analysis. ^f1
- Original, 2024, ε=1: best-tested substitute/undefended/target accuracies: Caltech256 75.17/83.00/85.67%; CIFAR10 85.36/87.86/93.70% ("Max Accuracy", Tables 2,5, pp. 5313–14). As of 2026-10-15; original source account/analysis. ^f2
- Original, 2024: tested OOD detection has "AUROC ≥ 0.8" at ε≤0.75; hard-label output gives 0.5 (§4.3, p. 5316). As of 2026-10-15; original source account/analysis. ^f3

## Views

Tang et al. favor ModelGuard-S’s utility-constrained protection (§4.2). Credible comparative evidence, not extraction prevention: CIFAR10 retains substantial utility for attackers. ^v1

## Summary

ModelGuard constrains extraction by quantizing output confidence vectors; its S variant preserves target top-1 predictions and compares favorably with tested defenses and adaptive attacks on image classifiers. The measured substitute accuracies still support substantial attacker task performance, and neither the image experiments nor the utility-loss theory establish prevention of arbitrary extraction or a safe response-rate threshold.

## Key numbers

At ε=1, maximum tested substitute accuracy is 75.17% on Caltech256 and 85.36% on CIFAR10 (Tables 2/5; f2).

## Methods and limits

Four image-classification targets, not LLMs. Theory bounds prediction-recovery loss; parameter-distance linkage requires smoothness and matching architectures (§3.2, Appendix A). Perfect Bayes attack untested; approximation may be biased (§6). Query-only threat model permits unlimited queries (§2); no enforced byte-rate cap. Table text checked; plot values not visually verified.
