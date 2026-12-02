---
type: source
kind: paper
title: "SOCK: A Benchmark for Measuring Self-Replication in Large Language Models"
author: ["Chavarria, Justin","Raizada, Rohan","White, Justin","Alhetairshi, Eyad"]
issued: 2025-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.25643"
doi: "10.48550/arXiv.2509.25643"
arxiv: "2509.25643"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Autonomous replication and persistence of AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SOCK: A Benchmark for Measuring Self-Replication in Large Language Models

**Provenance.** Found in a timing search. Read primary v3 (2025-12-09), including tasks, scoring, limits and results. OpenReview PDF route returned a browser challenge. Contains AI-directed task instructions, omitted.

**Who is behind it.** Authors list Albion College, Hunter College, G.I. and University of Arizona. Self-designed preprint benchmark; no independent audit established.

## Facts

- Current suite "limits replication depth to one per task" (§5.3). As of December 2025 edition; original design. ^f1
- "26 successful completions" across 40 model–task pairs (§6.1); eight models and five tasks. Same edition; original results. ^f2
- Score uses "time to initial replication" (§4.1), but the paper gives aggregate scores rather than usable elapsed-time distributions. Same edition; original metric and publication limit. ^f3

## Views

- Authors assess efficiency and budget adherence as central to their score (§6.2); this describes the constructed metric, not demonstrated superiority over responders. ^v1
