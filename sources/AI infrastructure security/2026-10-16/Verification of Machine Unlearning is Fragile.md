---
type: "source"
kind: "paper"
title: "Verification of Machine Unlearning is Fragile"
author: ["Zhang, Binchi","Chen, Zihan","Shen, Cong","Li, Jundong"]
issued: "2024-08-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2408.00929"
doi: "10.48550/arXiv.2408.00929"
arxiv: "2408.00929"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/Verification of Machine Unlearning is Fragile.md"
---

# Verification of Machine Unlearning is Fragile

## Provenance

Escher draft checked against arXiv v2, especially §§4–5 and appendices. Bib verifies initial publication 2024-08-01; read v2 is April 21, 2026. No replication.

## Who is behind it

Binchi Zhang, Zihan Chen, Cong Shen and Jundong Li, University of Virginia, evaluate their own attacks on unlearning verification.

## Facts

- The retraining attack yields "exact 0 verification error" (§5.1, v2). Original April 21, 2026 edition: actual retained-data training is replayed, but minibatch selection depends on forgotten samples (§4.2). Update/sample exclusion alone does not test selection independence. ^f1

- Forging stays below tolerance in "most steps" (§5.1), while Appendix C says it "cannot circumvent arbitrarily strict reproducing verification". Original v2 qualification, 2026-04-21; not an every-step or arbitrary-threshold guarantee. ^f2

## Views

- The authors argue that verification can be fragile when a narrow replay statement differs from intended forgetting. They explicitly limit practical forging under sufficiently strict verification, rather than claiming an unconditional impossibility theorem. ^v1

## Summary

The paper considers a malicious provider that wants to retain influence from data users asked to remove. One attack genuinely retrains using allowed data but chooses batches with information from forgotten records; another constructs a history close enough to pass tolerant replay. The first exposes a gap between sample exclusion in recorded updates and independence of the selection process. The second depends on a nonzero acceptance tolerance.

Experiments involve image classifiers and compare replay, utility, membership and backdoor outcomes. The reported low forging errors occur in most steps, not necessarily every step. Appendix C expressly rules out circumventing arbitrarily strict replay with the practical forgery, and the backdoor checks reject forging in the described experiment. These are conditional attacks on particular verification arrangements, not breaks of SNARK soundness. No language-model deletion or physical erasure experiment was read. Formal results additionally rely on boundedness, smoothness and learning-rate conditions.

## Key numbers

- Read version v2, 2026-04-21; initial preprint 2024-08-01. Exact-zero replay and most-step tolerant forgery are different outcomes (§5.1).

## Methods and limits

Provider controls model/data/training; deployed-checkpoint equality assumed verifiable. Image-model experiments and conditional mathematical assumptions; no universal impossibility result.

## Versions

[Read arXiv v2](https://arxiv.org/html/2408.00929v2), revised 2026-04-21; identifier helper verifies the initial 2024-08-01 record. Draft references ICML 2024; no unchanged-edition equivalence is assumed.
