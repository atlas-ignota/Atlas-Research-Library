---
type: source
kind: paper
title: "Physical Time as a Missing Dimension of Robot Policy Memory Dynamics"
author: ["Liang, Yushen","Peng, Yue","Jin, Baosheng","Zhang, Tianluo","Zhang, Xinyu","Zhou, Shuyi","Chen, Zhuoran","Liu, Xinqi","Wan, Shenji"]
issued: "2026-10-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.20524"
doi: "10.48550/arXiv.2610.20524"
arxiv: "2610.20524"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Real-time robot inference and network delay"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.20524v1"
imported-from: "inbox/dot 2026-10-15/Physical-Time Memory - Sparse Observations Are Not Complete Service Loss.md"
---

# Physical Time as a Missing Dimension of Robot Policy Memory Dynamics

## Provenance

Candidate from dot 2026-10-15/Physical-Time Memory - Sparse Observations Are Not Complete Service Loss.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 4 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML byline/abstract; §§4.1–4.4 and Appendix D/E protocol excerpts; 041 fd 2 b 3 e 46 cb 36 c.txt. Reviewed edition: 2610.20524 v1, 14 October 2026.

Read text: [primary edition](https://arxiv.org/html/2610.20524v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

NYU Shanghai and University of Electronic Science and Technology of China. Read HTML methods, controlled results, hardware protocol and Appendices D.1–D.6/D.10/E; code, videos and plots uninspected. Developer preprint; replication unverified.

## Facts

- Sparse cadence keeps actions running. "actions continuing between queries" (§4.1 Separating duration from observation count). As of 2026-10-14. Original study or issuing organization’s own account. Models trained at 0.1 s observation intervals; evaluated at 10 Hz, 5 Hz, jitter and dropout. This is not indefinite inference outage. ^f1

- Real-robot comparison has 20 evaluation trials/method and 50 demonstrations/task. "20 evaluation trials per method" (§4.3). As of 2026-10-14. Original study or issuing organization’s own account. Galaxea A1; reactive backbones are the comparator, so hardware comparison does not isolate memory-update design. ^f2

- Clock rescaling destroys success on Button/Passage. "Both scalings eliminate success" (§4.2). As of 2026-10-14. Original study or issuing organization’s own account. Weights and physical schedules fixed; supplied intervals halved/doubled; timing depends on supplied clock. ^f3

- 77.5% vs 62.1% averages task and schedule performance equally. "three training seeds" (§4.1, Table 1 and paragraph after table). As of 2026-10-14. Original study or issuing organization’s own account. Diffusion Policy TFP vs S4 D+Δt; π0.5 equivalent rates 73.3% and 66.8%. ^f4

## Views

- Authors argue memory should evolve over physical time. Analyst inference: timing robustness and safety/outage behavior need separate evaluations. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Temporal Flow Policy advances persistent policy memory over measured elapsed time. Controlled task/schedule averages favor TFP against time-aware recurrent/state-space controls. Clock interventions support a causal role for interval inputs. Real-robot sequencing/timing comparisons use reactive baselines; successful task timing is not a measurement of outage recovery or safe stopping.

## Key numbers

- Real-robot comparison has 20 evaluation trials/method and 50 demonstrations/task. (§4.3).
- 77.5% vs 62.1% averages task and schedule performance equally. (§4.1, Table 1 and paragraph after table).

## Methods and limits

Three training seeds in controlled timing comparisons; fixed 10 Hz training, altered observation cadence at evaluation. Real robot 50 demonstrations/task and 20 trials/method. Simulation success endpoints and selective physical tasks do not establish production reliability. Videos, plots, code and timing annotations not independently audited.
