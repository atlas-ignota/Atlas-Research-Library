---
type: source
kind: paper
title: "Evaluating the Security of Logic Locking on Deep Neural Networks"
author: ["Li, You","Zhao, Guannan","He, Yunqi","Zhou, Hai"]
issued: "2024-06-23"
publisher: "Proceedings of the 61st ACM/IEEE Design Automation Conference"
link: "https://doi.org/10.1145/3649329.3658248"
doi: "10.1145/3649329.3658248"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluating the Security of Logic Locking on Deep Neural Networks

**Provenance.** Primary DAC2024 attack paper, found while tracing hardware-keyed neural locking. DOI helper verified title/byline/date. Methods, threat model and evaluation read; Table 1 visually checked against PDF p.6.

**Who is behind it.** Northwestern researchers; NSF grants 2113704/2148177 acknowledged. The team develops a decryption attack on HPNN sign-flip neuron locking. It does not demonstrate breaking Deep-Lock/NN-Lock's S-box weight encryption.

## Facts

- The attacker holds distributed weights/architecture and can query an authorized working model for output vectors; it cannot directly extract the protected key. The attack requires no access to "training data" (§2.3). As of DAC2024; original access model. ^f1
- Combined algebraic key inference, learning and correction reaches "100%" key fidelity in all instances (§4.4):128-bit keys for MLP/LeNet and 196-bit keys for ResNet18/ReLU-ViT. These are exact key-bit endpoints, not necessarily a large improvement over wrong-key utility. As of 2024-06-23; original source. ^f2
- Table 1, p.6, "DNN Decryption Attack": MLP128 bits,0.35s/444 queries; LeNet128,10.02s/1,464; ResNet18 196,1,246.71s/122,744; ReLU-ViT196,6,705.39s/95,808. Row/column alignment visually checked. Experiments use a 2.4GHz CPU and RTX A 6000. As of 2024-06-23; original source. ^f3
- Larger tested ResNet/ViT models retain substantial accuracy under random wrong keys (Table 1; wrong-key baseline cell "98.7%"); thus these experiments do not start from a universally useless checkpoint. The ReLU-ViT has 12 attention blocks; no parameter counts are supplied (§4.2). As of 2024-06-23; original source. ^f4

## Views

- Li and colleagues argue that independent effects of neuron key bits and piecewise-linear activations permit divide-and-conquer recovery, defeating the intuition that attacking the entire key is necessarily exponential (§§3–4). ^v1

## Summary

This is a concrete attack on hardware-rooted neural logic locking when an adversary owns the protected device and can query its functioning model. It exploits the relationship between sign flips, activation boundaries and selected input-output pairs. A layered procedure combines key-bit inference with learning and error correction and recovers every tested key.

Query counts and execution times are unusually explicit. They show recovery with hundreds to roughly 123,000 chosen oracle calls, with the slowest listed case taking about 112 minutes. They do not establish an attack from an isolated stolen checkpoint, because a working authorized oracle is needed. Nor should the result be generalized to all keyed weight encryption: HPNN sign-flip locks and Deep-Lock's S-box scheme are different constructions.

## Key numbers

- Key sizes 128/196 bits; up to 122,744 queries.
- Slowest listed case 6,705.39s; exact key fidelity100% (Table 1).

## Methods and limits

Authors' controlled experiments, no independent execution here. Full text unavailable: the inspected author PDF says "For all other uses, contact the Owner/Author." DOI metadata separately lists CC BY 4.0; this conflict was not resolved, so no full-text copy is made.

## Versions and access

Author PDF read: https://www.youl.org/paper/li2024evaluating.pdf .
