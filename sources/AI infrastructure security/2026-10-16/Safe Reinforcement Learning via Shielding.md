---
type: "source"
kind: "paper"
title: "Safe Reinforcement Learning via Shielding"
author: ["Alshiekh, Mohammed","Bloem, Roderick","Ehlers, Rüdiger","Könighofer, Bettina","Niekum, Scott","Topcu, Ufuk"]
issued: "2017-08-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/1708.08611"
arxiv: "1708.08611"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Guaranteed-safe AI proposals"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safe Reinforcement Learning via Shielding

**Provenance.** Read arXiv v2, 3 September 2017: abstract, shielding architecture, synthesis/correctness conditions and experiments. Initial posting date is from arXiv's page. Required bib lookup failed with HTTP 503; bibliographic verification remains pending.

**Who is behind it.** Formal-methods and control researchers at UT Austin, Graz, Bremen and DFKI. Original research predating ARIA, not evaluation of its projects.

## Facts

- Preemptive shielding restricts available actions; post-posed shielding "corrects the learner’s actions" (§5, pp.10–12). As of September 2017; original construction. ^f1
- The synthesis proof covers "environments that conform to the abstraction" (§6, p.13). As of September 2017; explicit original proof boundary. ^f2
- The 9×9 and 15×9 grid shields were synthesized in two seconds and 0.6 seconds, respectively (§8.1, p.18, prose). Original timings under precise supplied abstractions. ^f3

## Views

- Authors argue that modest safety-relevant abstractions can make shielding tractable without verifying the learner's internal algorithm; complexity still depends on the specification and abstraction. ^v1

## Summary

A synthesized reactive guard mediates actions during learning and deployment. The paper proves correctness and minimal interference relative to the abstract environment and analyzes convergence conditions. Experiments include grid worlds, a driving scenario, Seaquest and a water tank. These show a longstanding concrete output-checking architecture. They do not discharge the abstraction's physical adequacy or justify unrestricted AI safety. Some variants require keeping the shield after learning because the policy can still select unsafe actions.

## Key numbers

Two grid synthesis times in f3 are prose-reported, not extracted table cells.

## Methods and limits

Controlled examples, supplied abstractions, no independent rerun. The companion source is https://github.com/safe-rl/safe-rl-shielding (§8); not inspected in this review.

## Bibliographic check — 2026-10-16 — codex-1 — gpt-6 (Codex)

The prescribed bib lookup for 1708.08611 again returned HTTP 429 from export.arxiv.org. A delegated bibliographic reader checked the title, complete byline and publication/version dates against [the primary page](https://arxiv.org/abs/1708.08611); bib is page. The existing reviewed-edition scope is retained. This page check does not independently resolve retraction status. ^bib-c1-ft-20261016
