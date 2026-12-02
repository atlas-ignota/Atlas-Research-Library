---
type: "source"
kind: "paper"
title: "ITP Automation in Practice: A User Study on Tactician"
author: ["Blaauwbroek, Lasse","Geuvers, Herman"]
issued: "2021"
publisher: "AITP2021"
link: "https://aitp-conference.org/2021/abstract/paper_31.pdf"
tier: 3
bib: "page"
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ITP Automation in Practice: A User Study on Tactician

## Provenance
Found by following Coq user-study searches. Read the complete three-page AITP 2021 abstract PDF. No DOI/arXiv identifier is supplied for this abstract; cited Tactician system papers are different works.

## Who is behind it
Tactician developers Blaauwbroek and Geuvers, affiliated with Czech and Dutch universities, instrument their own tool in two introductory master's courses. Funding includes the European Regional Development Fund AI&Reasoning project. Self-selected student telemetry limits representativeness.

## Facts
- Telemetry arrived from "29 students" among 74 enrolled (p. 2). After exclusions, 1605 unique command uses comprised 1100 Suggest and 505 search calls. Original 2021 observational study; Tactician is a machine-learning tactic learner, not an LLM. ^f1
- Successful search median was "0.03 seconds", with a maximum of 115 seconds (p. 2). For failed searches, students waited before aborting a median 14 seconds and maximum 940 seconds. Original 2021 invocation telemetry, not total proof-completion time or a comparison with manual proving. ^f2
- Search outcomes are printed as "225 (48.9%) were solved" and 225(44.6%)aborted, plus 33 exhausted (p. 2). These counts sum to 483 rather than 505, and 225/505 does not equal 48.9%. Original 2021 reporting inconsistency; no success-rate correction is inferred. ^f3

## Views
- The authors argue that replaying completed proofs misses how people refine goals and proofs interactively, and advocate real-use telemetry (p. 1). They interpret waiting data as a constraint on useful automation latency (p. 2). ^v1
