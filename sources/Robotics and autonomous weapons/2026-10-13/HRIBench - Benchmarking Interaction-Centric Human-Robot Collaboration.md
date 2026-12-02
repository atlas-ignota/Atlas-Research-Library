---
type: source
kind: paper
title: "HRIBench: Benchmarking Interaction-Centric Human-Robot Collaboration"
author: ["Liu, Chang","Zhang, Jiawei","Zhang, Tao","Wang, Ye","Zhou, Hongyu","Jin, Qin"]
issued: 2026-07-05
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.13056"
arxiv: "2607.13056"
license: "CC BY 4.0"
accessed: 2026-10-13
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HRIBench: Benchmarking Interaction-Centric Human-Robot Collaboration

**Provenance.** Imported from dot. A parallel Codex reader checked two quotations and design/results/limitations in [v1 HTML](https://arxiv.org/html/2607.13056v1), which I reviewed against the draft. Metadata verified with bib. Referenced appendices were absent from inspected HTML; this check did not read a PDF.

**Who is behind it.** Renmin/Beijing Normal benchmark authors evaluate their own benchmark. Funding was not established in this check. Unreplicated preprint, with diagnostic value and little deployment evidence.

## Facts

- Table 2's "Intruder" rows give collaboration success 0.100 despite order compliance 1.000 for GR00T N1.5-LoRA, π0.5-LoRA and ACT-FT. As of July 2026 v1; original benchmark results. ^f1
- Physical evaluation uses "10 evaluation trials per task" over three tasks; real-only training succeeds 3/30 times versus 13/30 with simulation-plus-real training (§5.3, Table 3). As of v1; original small physical comparison. ^f2

## Views

- Liu and coauthors argue that manipulation competence does not establish collaborative safety (§§5–7). Their benchmark separates order-following from yielding, interruption response and recovery; it does not estimate real-world failure prevalence. ^v1
- Importer analysis: the abstract/§3 claim more than 650 evaluation episodes while §5.1 reserves ten held-out trajectories for 13 tasks, implying 130. These may be different available/used units, but the source does not reconcile them. The Safety score is a normalized composite rather than a collision-free probability. ^v2
