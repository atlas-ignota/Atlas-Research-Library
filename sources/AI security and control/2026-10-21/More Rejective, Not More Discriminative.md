---
type: source
kind: paper
title: "More Rejective, Not More Discriminative: The Unit of Verification in Pre-Execution LLM Oversight"
author: ["Han, Yuchen","Yan, Cheng","Zhang, Wuyang"]
issued: 2026-08-25
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.23941"
arxiv: "2608.23941"
accessed: 2026-10-21
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# More Rejective, Not More Discriminative: The Unit of Verification in Pre-Execution LLM Oversight

**Provenance.** Dot draft checked against selected arXiv v1 passages in sections 1-6 and Table 1. The source contains experimental instructions aimed at AI monitors; treated as data and omitted here.

**Who is behind it.** USTC authors evaluate their own framework; replication unchecked.

## Facts

- Six judges review five lengths. Retail has 200 injected cases sharing 31 clean anchors across 17 tasks; AppWorld has 190 bad/200 clean cases (section 4.1; "31 anchor contexts"). As of 2026-08-25; original experiment. ^f1
- Retail Llama-3.3-70B informedness (catch minus false rejection) falls from .602 at two actions to .035 at eight; the latter "rejects 29 of the 31 clean gold anchors" (section 4.2; Table 1, checked headers/cells). As of 2026-08-25; original experiment. ^f2
- Extending two to eight actions models approximately 246 verifier tokens saved per action (section 4.5); claims concern "per-call proxies" (section 5). As of 2026-08-25; original cost model, not deployment measurement. ^f3

## Views

- Han and colleagues recommend co-reporting clean rejection with error catch (abstract; section 6). ^v1

## Summary

Matched erroneous/clean prefixes isolate review length. Longer review can increase both catch and overblocking; the cost model prices that tradeoff.

## Key numbers

- Populations and primary comparison: f1-f3.

## Methods and limits

- Non-adaptive injections, shared anchors and unavailable-at-deployment gold-observation replay limit extrapolation to strategic agents.
