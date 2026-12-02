---
type: source
kind: paper
title: "Modular Safety Guardrails Are Necessary for Foundation-Model-Enabled Robots in the Real World"
author: ["Kim, Joonkyung","Chen, Wenxi","Soleymanzadeh, Davood","Ding, Yi","Gao, Xiangbo","Tu, Zhengzhong","Zhang, Ruqi","Fei, Fan","Veer, Sushant","Lyu, Yiwei","Zheng, Minghui","Gu, Yan"]
issued: 2026-02-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.04056"
arxiv: "2602.04056"
accessed: 2026-10-14
license: "CC BY-SA 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Modular Safety Guardrails Are Necessary for Foundation-Model-Enabled Robots in the Real World

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and Appendix A. No implementation evaluated here.

## Who is behind it

Texas A&M/Purdue authors with Amazon and NVIDIA contributors; architecture position paper, not evaluated guardrail implementation.

Draft’s assessment: Academic/industry position preprint, including Amazon and NVIDIA affiliations. Useful design agenda; advocacy for modularity is not a demonstration of necessity or sufficiency.

## Facts

- The definition requires a “non-bypassable, execution-time safety architecture”. Section 6.1. Monitoring and intervention are separate, with decision and action gates. This specifies a desired property rather than proving implementation integrity. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Authors acknowledge “correlated failure modes” when guardrails share model training or design. Section 6.4. Different model brands therefore need not supply independent protection. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Appendix A's end-to-end VLA example provides “limited decision safety”. It bypasses the decision gate when no explicit plan is produced, retaining action filtering. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors distinguish physical constraints, semantic appropriateness and human expectations; propose uncertainty-preserving interfaces and coordinated conservatism rather than independently strict filters. Moderate weight as design guidance. ^v1

Analyst: the household and warehouse examples are illustrative scenarios, not reported intervention trials. Ask for measured latency, shared-error dependence, complete command mediation and safety under monitor failure. Stopping while holding a hazard challenges the assumption that halting is always the safest response. ^v2

## Summary

The paper separates physical action constraints, semantic decision appropriateness and human expectations. It argues these evolving requirements call for a safety authority outside the foundation-model autonomy stack. Monitoring supplies evidence to a high-level decision gate and an execution-time action gate, with explicit interfaces and non-bypassable mediation. The authors emphasize preserving uncertainty and coordinating conservatism so stacked filters do not make behavior infeasible. Their independence requirement faces shared training data and correlated model failures; latency also demands fallback design. Deployment examples illustrate how modules might work, including a VLA without an explicit plan that bypasses the decision gate. They establish a design agenda, not measured safety improvement or universal necessity.

## Key numbers

- Three safety dimensions; two intervention gates (§§3,6.2).

## Methods and limits

- No measured latency, adversarial integrity, common-mode failure rate or implementation sufficiency demonstrated.

## Source check — 2026-10-14

- f1: verified (§6.1 Definition1). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2602.04056v1).
- f2: verified (§6.4). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2602.04056v1).
- f3: verified (AppendixA ExampleC). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2602.04056v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2602.04056v1).
- [Source edition / access route](https://arxiv.org/abs/2602.04056).
