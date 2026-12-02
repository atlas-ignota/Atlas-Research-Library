---
type: source
kind: paper
title: "Towards Guaranteed Safe AI: A Framework for Ensuring Robust and Reliable AI Systems"
author: ["Dalrymple, David \"davidad\"", "Skalse, Joar", "Bengio, Yoshua", "Russell, Stuart", "Tegmark, Max", "Seshia, Sanjit", "Omohundro, Steve", "Szegedy, Christian", "Goldhaber, Ben", "Ammann, Nora", "Abate, Alessandro", "Halpern, Joe", "Barrett, Clark", "Zhao, Ding", "Zhi-Xuan, Tan", "Wing, Jeannette", "Tenenbaum, Joshua"]
issued: 2024-05-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2405.06624"
arxiv: "2405.06624"
accessed: 2026-10-13
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Engineering assurance cases for AI safety", "Guaranteed-safe AI proposals"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards Guaranteed Safe AI

**Provenance.** Found by searches for formal safety end states. Read [v3 HTML](https://arxiv.org/html/2405.06624v3), especially §§3–5; initially consulted v2, then checked the latest edition, dated 8 July 2024. The supplied bibliography helper verified the original submission record. Full text wanted for a retrieval lane.

**Who is behind it.** A position paper by AI and formal-methods researchers, with affiliations including ARIA, Oxford, Mila, Berkeley, MIT, Stanford and FAR AI. Authors include proponents and programme designers of the proposed approach; this is not independent certification. Affiliations are printed in the paper; funding was not checked.

## Facts

- The architecture has "three core components" (abstract): world model, safety specification and verifier. Original framework, as of July 2024. The guarantee is relative to that model. ^f1
- The authors explicitly recognize that "even a perfect model of physical dynamics is insufficient for safety" (§3.2, footnote 7): initial and boundary conditions also need evidence. Original qualification, July 2024. ^f2
- Proposed deployments include compute-centre management and verified replacement of legacy software/hardware (Examples 4.5–4.6). The latter requires specifying "a lack of bugs or vulnerabilities". Original examples, July 2024; no implementation result is reported. ^f3

## Views

- Dalrymple and colleagues propose mediating opaque AI through explicit models, specifications and proof certificates. They identify model accuracy/uncertainty, difficult harm semantics, Goodhart effects and verification cost as unresolved challenges (§§3.2–3.4). Confidence is an advocacy judgment, not a calibrated deployment forecast. ^v1
- The authors recommend runtime checks, trustworthy fallback controllers and finite authorization horizons (§5). Model mismatch should trigger safe transition; simply stopping a safety-critical controller can itself be dangerous. Partial infrastructure defenses remain valuable even if the comprehensive vision fails. ^v2

## Summary

Guaranteed Safe AI is a family of architectures rather than one algorithm. It aims to make the assumptions supporting a safety claim explicit and produce quantitative assurance conditional on those assumptions. The acting AI can remain uninterpretable: the system can instead verify its outputs against a separate model of their consequences. The framework permits probabilistic bounds and finite-time certificates, rather than requiring zero real-world risk.

For infrastructure, the proposed endpoint includes verified tenant isolation and resource allocation, software reimplementation, and safety-critical controllers with monitored fallback. The trusted boundary moves from an AI's intentions to the specification, model, checker and deployment mechanism. The paper does not establish that all these components can be built at the necessary scale.

The authors distinguish nondeterministic uncertainty from merely assigning probabilities. A model can conservatively cover several possible human behaviors without predicting one exactly. Such coverage helps only if the real behavior belongs to the covered set and the remaining uncertainty is adequately represented. Open-ended harm predicates and learned conceptual bindings create further problems: passing a proof check does not establish that the specification captures what humans wanted.

Their deployment proposal limits exposure while models are checked and updated. Runtime observations can invalidate model assumptions, prompting a trustworthy backup controller. The paper presents this as defense in depth and supports a portfolio that also develops nearer-term empirical methods.

## Key numbers

- Three architectural components (abstract; ^f1).
- Verifier levels 8–10 are proposed for strong guarantees (§3.4): finite-time coverage bounds, sound failure bounds, and human-readable proof. These are assurance categories, not benchmark scores.
- Footnote 9 gives the illustrative horizon bound `(1 − epsilon)^n` when per-step model error is appropriately bounded (§3.2); no empirical epsilon is supplied.

## Methods and limits

Position paper and literature synthesis, with proposed examples rather than deployment trials. Reliability depends on sound abstractions, uncertainty handling, observation quality, adequate specifications, verification tractability and the actual enforcement/fallback substrate. Full-system catastrophic-risk reduction is not measured.
