---
type: source
kind: paper
title: "Failure-Resilient Multi-Robot Coordination with $k$-Connectivity Constrained Submodular Maximization"
author: ["Hwang, Yoonjae","Kim, Hojune","Novoseller, Ellen","Shi, Guangyao","Sukhatme, Gaurav S."]
issued: 2026-10-09
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.13049"
arxiv: "2610.13049"
accessed: 2026-10-13
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Real-time robot inference and network delay"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Failure-Resilient Multi-Robot Coordination with $k$-Connectivity Constrained Submodular Maximization

**Provenance.** Imported from dot. A parallel Codex reader checked two quoted claims, assumptions, experimental conditions and conclusion in [arXiv v1](https://arxiv.org/html/2610.13049v1); I reviewed its extraction and draft. Metadata verified with bib. Proofs were not independently verified.

**Who is behind it.** USC/Army DEVCOM ARL authors acknowledge Army cooperative agreement W911NF-17-2-0181. This is an Army-supported methods preprint, with formal and simulation evidence rather than deployed fleet validation.

## Facts

- Assumption 2 permits robots to "temporarily disconnect mid-trajectory" (§III-C). As of October 9, 2026; original definition limiting the guarantee to committed endpoints. ^f1
- The experiment reports 100% "of outputs" connected over 3,619 instances (§V-C). As of v1; original endpoint-connectivity simulation result, not continuous communications availability. ^f2

## Views

- Hwang and coauthors argue the method improves coordination resilience, while leaving stronger unconditional geometry results and real-communication hardware testing open (§VI). No measured deployment-safety guarantee is supplied. ^v1
- Importer analysis: the separate sparse-network evaluation has disconnection in 12.5% of planning cycles versus 24.7%/27% baselines (§V-E). Different conditions and endpoints prevent merging this with the 100% result into unconditional reliability. ^v2
