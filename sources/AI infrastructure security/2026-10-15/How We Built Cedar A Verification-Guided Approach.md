---
type: "source"
kind: "paper"
title: "How We Built Cedar: A Verification-Guided Approach"
author: ["Disselkoen, Craig","Eline, Aaron","He, Shaobo","Headley, Kyle","Hicks, Michael","Hietala, Kesha","Kastner, John","Mamat, Anwar","McCutchen, Matt","Rungta, Neha","Shah, Bhakti","Torlak, Emina","Wells, Andrew"]
issued: "2024-07-10"
publisher: "Companion Proceedings of the 32nd ACM International Conference on the Foundations of Software Engineering"
link: "http://dx.doi.org/10.1145/3663529.3663854"
doi: "10.1145/3663529.3663854"
arxiv: "2407.01688"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of cloud isolation and control components","Formal verification of AI infrastructure"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How We Built Cedar: A Verification-Guided Approach

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Followed Cedar lead 15046. Read [v1 HTML](https://arxiv.org/html/2407.01688v1), including §§3–4 and Appendix A. July 1 is the preprint submission date; its header separately identifies [FSE Companion 2024](https://doi.org/10.1145/3663529.3663854). Adds empirical failure cases beyond the held Lean blog.

**Who is behind it.** Predominantly AWS developer team; first-party process evidence.. Cedar's predominantly AWS engineering/research team; firsthand process evidence, self-assessment rather than independent replication.

## Facts

- Proof work found 4 bugs; differential/property testing found 21 additional bugs . Original reported discoveries; July 2024. Source text: "21 additional bugs" (Abstract). source edition 2024-07-10; original documented statement; checked 2026-10-15. ^c2i-20261015-126-f1
- Test generators are inherently unable to find bugs outside the scope . Original methodological limitation; July 2024. Source text: "inherently unable to find bugs outside the scope" (§4.3, Limitations). source edition 2024-07-10; original documented statement; checked 2026-10-15. ^c2i-20261015-126-f2

## Views

- Disselkoen et al. favor maintainable Rust plus proved models over extracted production code (§1). Weight as experienced engineering judgment, not a universal cost comparison. ^c2i-20261015-126-v1

## Summary

Proofs establish model properties; differential random testing checks implementation agreement, and property testing covers unmodeled components. Neither testing layer proves Rust refinement.

## Key numbers

- Proof work found 4 bugs; differential/property testing found 21 additional bugs . Original reported discoveries; July 2024. (Abstract).

## Methods and limits

Correlated, type-directed input generation improves meaningful coverage; line coverage alone is insufficient (§4). No independent bug census.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://arxiv.org/abs/2407.01688v1
- https://arxiv.org/html/2407.01688v1
