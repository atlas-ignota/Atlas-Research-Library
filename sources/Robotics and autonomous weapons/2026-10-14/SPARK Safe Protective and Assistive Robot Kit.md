---
type: source
kind: paper
title: "SPARK: Safe Protective and Assistive Robot Kit"
author: ["Sun, Yifan","Chen, Rui","Yun, Kai S.","Fang, Yikuan","Jung, Sebin","Li, Feihan","Li, Bowei","Zhao, Weiye","Liu, Changliu"]
issued: 2025-02-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.03132"
arxiv: "2502.03132"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation","Learned humanoid safety monitors and fallback validation"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SPARK: Safe Protective and Assistive Robot Kit

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read framework, experimental setup, results, hardware demonstrations and limitations. Controller derivations and appendices not audited.

## Who is behind it

Carnegie Mellon Robotics Institute developers evaluate their own toolkit; NSF grant2144489.

Draft’s assessment: CMU laboratory preprint, NSF-supported. Useful comparison and hardware feasibility evidence; developers evaluate their own platform with simplified dynamics.

## Facts

- The benchmark includes “8 benchmark tests” comparing five controllers with task-specific parameter selection. §V; results are tuned, not parameter-free deployment performance. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- The whole-body model uses a “floating base” to decouple locomotion perturbations. §IV-A; hardware demonstrations use Unitree G1 and external sensing. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- First-order control assumes an “arbitrary velocity command immediately”; authors acknowledge torque limits and model mismatch. §IX. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors promote composable safety filters and benchmarking. Moderate weight for engineering usefulness, low for universal humanoid safety guarantees. Distance-based averaged safety scores are not injury probabilities or worst-case guarantees. ^v1

Analyst: audit denominators before reusing success rates. §V reports fifty feasible settings, yet Table 2 includes proportions such as .9667 and .9833, inconsistent with a single fifty-trial binary denominator. Aggregation is unclear. The text also ambiguously defines the denominator of conditional success. Avoid quantitative superiority claims until code or authors resolve these details. ^v2

## Summary

SPARK combines configurable robot, task, policy and safety modules to compare five safe controllers across eight simulation settings. It also demonstrates controllers on a Unitree G1 with external sensing. Whole-body tests simplify locomotion to a floating base, while first-order control assumes immediate velocity tracking. Authors acknowledge torque-related delay, model mismatch and inability to distinguish unavoidable collisions from method failures. Tuned settings compare safety-efficiency tradeoffs rather than parameter-free deployment. The success section says fifty feasible environments, but some table proportions do not correspond to a single fifty-trial binary denominator; conditional-success wording is also ambiguous. This makes the toolkit useful while weakening unchecked quantitative rankings or guarantees about real humanoid injury risk.

## Key numbers

- Eighttests/fivecontrollers (§V-A).
- 50feasible settings,200step maximum (§V success); Table2 rates include.9667/.9833.

## Methods and limits

- Simplified dynamics; tuned parameters; unclear success aggregation; hardware demos not statistical reliability trials.

## Source check — 2026-10-14

- f1: verified (§V-A Experimental Setup). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2502.03132v1).
- f2: verified (§IV-A Configuration Options). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2502.03132v1).
- f3: verified (§IX Limitations). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2502.03132v1).

- Draft denominator concern holds in primary text. Avoid inferred trial count or superiority percentages.

## Versions and access routes

Draft edition title: SPARK: A Modular Benchmark for Humanoid Robot Safety. The canonical title above follows the bibliography helper; this is retained as an edition/metadata difference.

- [Source edition / access route](https://arxiv.org/html/2502.03132v1).
- [Source edition / access route](https://arxiv.org/abs/2502.03132).
