---
type: source
kind: paper
title: "Proof-of-Learning is Currently More Broken Than You Think"
author: ["Fang, Congyu", "Jia, Hengrui", "Thudi, Anvith", "Yaghini, Mohammad", "Choquette-Choo, Christopher A.", "Dullerud, Natalie", "Chandrasekaran, Varun", "Papernot, Nicolas"]
issued: 2023-07
publisher: "2023 IEEE 8th European Symposium on Security and Privacy (EuroS&P)"
link: "http://dx.doi.org/10.1109/EuroSP57164.2023.00052"
doi: "10.1109/eurosp57164.2023.00052"
arxiv: "2208.03567"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://doi.org/10.15223/policy-009"
csl-type: proceedings-article
oa-url: "https://arxiv.org/pdf/2208.03567"
oa-version: "submittedVersion"
---

# Proof-of-Learning is Currently More Broken Than You Think

**Provenance.** Read arXiv v2 (2023-04-17) with a parallel reader; preprint: https://arxiv.org/abs/2208.03567. The full-text pass downloaded and checked that edition on 2026-10-13; the DOI metadata describes the proceedings publication.

**Who is behind it.** Toronto/Vector and industry researchers, with government and industry sponsors. Bibliography helper verified the proceedings record and returned `retracted: false` on 2026-10-13.

## Facts
- Infinitesimal-update spoofing constructs acceptable checkpoints with interpolations and tiny learning rates: "no training is required" (§6.1, PDF p.10). As of the 2023 paper; original attack. ^f1

- An adaptive threshold rejects the two studied noise-threshold attacks, while remaining "still not provably optimal" (§4.1.3, PDF p.7; Figure 11, p.19). As of arXiv v2, April 2023; original defense experiment, not a soundness proof. ^f2

## Views
- Authors conclude robust proof-of-learning verification requires unresolved understanding of optimization (§9); this is their dated assessment of the studied protocols. ^v1

## Summary

Proof-of-learning protocols try to establish that an expensive training process occurred by retaining and checking checkpoint trajectories. This paper examines why plausible-looking trajectories can fail to provide that assurance. A verifier must allow numerical deviation during replay, yet an attacker can exploit acceptance tolerances to construct evidence resembling training without performing the claimed computation. Infinitesimal-update spoofing is one particular attack whose stated setup requires no training; that property should not be generalized to every spoofing method.

The authors reproduce and strengthen attacks across verifier settings, investigate why earlier defenses fail, and discuss assumptions required to distinguish optimization from fabricated trajectories. Experiments use ResNet-20 on CIFAR-10 and ResNet-50 on CIFAR-100, normally with five repetitions. These tests reveal weaknesses in the studied noncryptographic protocols, rather than proving all future execution-verification approaches impossible.

An important counterpoint is the authors' adaptive-threshold defense. It rejects the two studied noise-threshold attacks in the reported experiments, though they do not establish that the threshold is provably optimal. This work motivates adversarial soundness checks before treating checkpoint similarity as provenance, while leaving later deterministic replay systems and cryptographic proofs to be evaluated on their own assumptions. The broader conclusion is a dated assessment that reliable verification requires deeper understanding of optimization, not a blanket refutation of every training-integrity proposal.

## Key numbers
- No training required for the stated infinitesimal-update attack (f1), not for every spoofing method.

- Adaptive threshold rejects both studied attacks in Figure 11, without a proof of optimality (f2).

## Methods and limits
Targets earlier noncryptographic PoL mechanisms. It does not refute all later replay protocols or cryptographic execution proofs.
