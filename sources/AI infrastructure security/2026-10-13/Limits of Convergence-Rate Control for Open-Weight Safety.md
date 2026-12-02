---
type: source
kind: paper
title: "Limits of Convergence-Rate Control for Open-Weight Safety"
author: ["Rosati, Domenic", "Zeng, Xijie", "Huang, Hong", "Dionicio, Sebastian", "Majumdar, Subhabrata", "Rudzicz, Frank", "Sajjad, Hassan"]
issued: 2026-02-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.18868"
arxiv: "2602.18868"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Limits of Convergence-Rate Control for Open-Weight Safety

**Provenance.** Safeguard literature search; reading agent read primary [v1 HTML](https://arxiv.org/html/2602.18868v1), especially §§6–7 and Table 8. Root checked the layer-injection experiments. Bibliography helper verified the record.

**Who is behind it.** Dalhousie, Vector Institute and IIM Bangalore affiliations. Killam, Vector and NSERC funding; Digital Research Alliance, Vector and CAIS compute acknowledged. Authors evaluate their own SpecDef mechanism. Reading agent reported the code link redacted; no reproduction attempted.

## Facts

- The 8B experiment is limited: "we only demonstrate spectral deformation on one layer" (§6). After adding three layers, the ELM-unlearned Llama-3.1-8B reaches WMDP-Bio accuracy 0.61 in 30 steps at deformation multiplier 10⁹ (Table 8). As of February 2026; original experiment, not a bypass of a fully protected 8B model. ^f1
- Full-model testing uses SmolLM2-360M, enlarged by defense to 876M. The largest reported bypass grows to 4.99B parameters and 9.30GB VRAM, with "7.5 seconds per step" versus 2.7 (§6). Same date; original measurements in that setup. ^f2

## Views

- Rosati and colleagues propose preserving inference while making subsequent optimization unstable, then show a conditional layer-injection bypass at increased parameter cost. The defense also obstructs benign training (§§6–7). This is a restricted cost tradeoff, not universal tamper resistance. ^v1

## Summary

SpecDef attempts to retain a model's current inference behavior while obstructing further optimization. Its adaptive attack adds parameters to reduce the numerical barrier. The paper distinguishes a full-model small-system experiment from a one-layer demonstration in a larger model; these establish different scopes of evidence.

This distinction is central to any proposed release equilibrium. Increasing the cost of modification can be useful even when a defense is bypassable, but the relevant comparison is an adversary's cheapest effective route. That route might use a different model, a different optimization method or a task requiring less competence. This is this lane's assessment framework, not a measured comparison supplied by the source.

The cost to legitimate users also matters. A model whose inference remains useful but whose customization is impaired provides a different form of access from ordinary open weights. A practical evaluation should measure both harmful adaptation resistance and the benign modifications that become unavailable.

The measured resource figures should be kept attached to their tested model and attack. They cannot be multiplied into a frontier-model evasion estimate without evidence about scaling, implementation and alternative attacks. Future work could apply the complete defense to a larger model, search adaptively for bypasses, and assess retained harmful-task capability rather than relying only on answer accuracy or refusal behavior.

## Key numbers

- Three injected layers; 30 steps; 0.61 WMDP-Bio accuracy on the one-layer 8B setup (Table 8; ^f1).
- 360M → 876M defended → 4.99B attacked; 9.30GB; 2.7 → 7.5 seconds/step (§6; ^f2).

## Methods and limits

- Theory plus controlled optimization experiments. Large-model protection is partial, and measured step cost is setup-specific.
- Reading focused on adaptive attacks and limitations; no independent replication or frontier deployment audit.
