---
type: "source"
kind: "paper"
title: "Using cross‐impact analysis for probabilistic risk assessment"
author: ["Salo, Ahti","Tosoni, Edoardo","Roponen, Juho","Bunn, Derek W."]
issued: "2021-09-20"
publisher: "FUTURES & FORESIGHT SCIENCE"
link: "http://dx.doi.org/10.1002/ffo2.103"
doi: "10.1002/ffo2.103"
accessed: "2026-10-13"
license: "http://creativecommons.org/licenses/by-nc/4.0/"
tier: 2
areas: ["Epistemics and persuasion","AI policy and governance"]
topics: ["Decision value of foresight and scenario planning"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Using cross‐impact analysis for probabilistic risk assessment

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. The importer checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary metadata and selected methods, quoted passages and surrounding qualification; no replication, code audit or complete reference check. Editions/copies: [DOI](http://dx.doi.org/10.1002/ffo2.103); [DOI](https://doi.org/10.1002/ffo2.103); [read copy](https://sal.aalto.fi/publications/pdf-files/papers/nor/psal22a_public.pdf).

**Who is behind it.** Salo, Tosoni, Roponen and Bunn develop probabilistic scenario/risk methods. The peer-reviewed article uses nuclear-waste examples and states Finnish nuclear-waste research support; it advocates a method the authors develop.

## Facts

- Optimization estimates risk bounds conditional on the elicited probability and consequence constraints. Exact excerpt: "lower and upper bounds" ([§3, PDF p.9](https://sal.aalto.fi/publications/pdf-files/papers/nor/psal22a_public.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- The biggest illustrative bound reduction follows adding tight near-independence constraints, rather than observing safer outcomes. Exact excerpt: "assumption of near-independence" ([§4, PDF p.12](https://sal.aalto.fi/publications/pdf-files/papers/nor/psal22a_public.pdf)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- The authors recommend probabilistic cross-impact constraints to make risk accounting coherent and auditable; the recommendation rests on formal structure and an illustration, not an intervention trial. No quantitative confidence level was stated in the passages examined. ^v1
- Importer assessment: calling the resulting upper bound conservative requires explicit confidence that the relevant distribution and consequences lie inside the assumed set. This is an importer inference. ^v2

## Summary

This article shows how cross-impact statements can constrain a joint distribution over scenarios and how those constraints can be combined with scenario-dependent consequences. The aim is to avoid treating a small collection of internally consistent stories as a complete risk assessment. In the paper's optimization formulation, marginal probabilities, conditional statements and bounds on cross-impact ratios restrict the feasible distributions. Minimizing and maximizing the consequence-weighted objective then produces lower and upper risk bounds. These are bounds within a specified model and elicited constraint set, rather than confidence intervals obtained from repeated observations of real systems. The illustrative nuclear-waste example makes that dependence visible. Adding cross-impact information produces one change in the upper bound, while adding tight near-independence assumptions produces a much larger change. The improved bound therefore reflects stronger assumptions as well as information structure; it cannot be read as a measured safety improvement. The authors also explain that scenario omission can understate a tail contribution unless the excluded risk is accounted for elsewhere. Of AI scenarios, the practical lesson is to preserve probability and consequence uncertainty and name every independence restriction. A mathematically conservative solution is useful only relative to the model that contains it. Missing mechanisms, poorly elicited constraints and understated consequences still require substantive scrutiny.

## Key numbers

- No quantitative outcome estimate is established by the two checked fact passages.

## Methods and limits

Mathematical constrained optimization and an illustrative radiological-risk example. Read §3 and selected §4 passages through the author's Aalto PDF; equation glyphs and derivations were not independently verified.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary metadata and selected methods, quoted passages and surrounding qualification; no replication, code audit or complete reference check. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
