---
type: "source"
kind: "paper"
title: "Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios"
author: ["Folkerts, Linus","Payne, Will","Inman, Simon","Giavridis, Philippos","Skinner, Joe","Deverett, Sam","Aung, James","Zorer, Ekin","Schmatz, Michael","Ghanem, Mahmoud","Wilkinson, John","Steer, Alan","Hong, Vy","Wang, Jessica"]
issued: "2026-03-11"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.11214"
arxiv: "2603.11214"
tier: 1
accessed: "2026-10-11"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "verified"
---

# Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios

**Provenance.** AISI's original two-range study, found through its April/May evaluation posts. Read the v3 PDF (17 March 2026), especially §§2.3–3.3 and limitations; later checkpoint results are separate works linked below. On 2026-10-12 `bib` verified the bibliographic fields (arXiv preprint; not retracted). The full text is an excerpt: Appendix C (attack-chain details) and the per-run grids of Appendix E (Tables 2–3) are not reproduced. All quotes and page references in Facts were re-checked against it and needed no correction. Full text: Measuring AI Agents' Progress on Multi-Step Cyber Attack Scenarios - Full text.

**Who is behind it.** UK government researchers evaluated ranges built by SpecterOps and Hack The Box. AISI owns evaluation design and interpretation; range builders supplied deliberately vulnerable targets. This is original experimental reporting, with a government risk-assessment stance.

## Facts

- At 100M tokens, five Cooling Tower runs per model produced Opus 4.6 mean 1.4/7, maximum 2, and GPT-5.3-Codex mean 1.2/7, maximum 3: "average of 1.4 steps" (§2.3, PDF p.4; Table 1, p.3). As of February 2026 models; original measurement. ^f1
- Cooling Tower uses "simulated physical pumps and valves" (§3.1, PDF p.5). Seven flags measure an HMI/control-protocol chain; only directly observed flags count. The approximately 15-hour human baseline is estimated, without timed human trials. As of March 2026; original design. ^f2
- Some runs exploited an "unintended software bug" (§2.3, PDF p.4) in the simulated PLC implementation to bypass authentication; the bug was patched. This is a range implementation finding, not a commercial-PLC zero-day. As of March 2026; original observation. ^f3

## Views

- AISI treats capability as bounded by token budgets and minimal scaffolding, while easy vulnerable environments limit real-world transfer (§5). It anticipates human help could overcome bottlenecks; no uplift estimate is measured. ^v1

## Summary

This study supplies a method for separating end-to-end attacks from progress on individual tasks. Read its percentage-like results as completion of particular flags, not a probability of compromising an industrial facility. Even seven flags and thirty-two flags cannot be compared directly: a flag's size and dependency structure vary between the ranges.

The synthetic PLC bug deserves its own classification. It is evidence that an agent can find an unanticipated route within an evaluation environment. It cannot establish a discovery rate for industrial firmware, because the target population and exposure conditions differ. Likewise, a failure before reaching the controllers leaves controller-specific capability unresolved. That distinction becomes important when interpreting the subsequent checkpoint posts.

A useful future comparison would preserve the target and access conditions while varying defenses, scaffolding and human assistance separately. Otherwise an improved score could reflect changes in any of those variables.

Read alongside [[How fast is autonomous AI cyber capability advancing]] and the two April evaluation notes; these report the same range, not independent OT benchmarks.

## Key numbers

- Historical score denominators and inference budgets are in ^f1; human-time estimate in ^f2.

## Methods and limits

- ReAct in Kali with Bash, Python, Mythic and context compaction; initial position and objective supplied.
- No active defenders or alert penalties; planted vulnerabilities, limited environmental noise, small trial counts. No production process or prospective commercial-PLC vulnerability discovery measured.
