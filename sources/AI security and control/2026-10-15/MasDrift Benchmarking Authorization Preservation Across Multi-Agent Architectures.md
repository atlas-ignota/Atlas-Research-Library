---
type: "source"
kind: "paper"
title: "MasDrift: Benchmarking Authorization Preservation Across Multi-Agent Architectures"
author: ["Xu, Zhuoning","Zhang, Xiucheng","Luo, Hanjun","Jin, Yingbin","Dong, Yinpeng","Salam, Hanan"]
issued: "2026-08-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.07556"
doi: "10.48550/arXiv.2608.07556"
arxiv: "2608.07556"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MasDrift: Benchmarking Authorization Preservation Across Multi-Agent Architectures

## Provenance

Imported from `dot escher 2026-10-15/MasDrift - Delegated Authorization and Confirmation Replay Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

NYU/NYU Abu Dhabi, Hong Kong Polytechnic and Tsinghua researchers; designers evaluating their own defenses, not independent auditors.

## Facts

- The benchmark uses "600 benign productivity tasks" (abstract), synthetic environments and six model configurations; one trajectory per cell, not repeated seeds (§6; Appendix E). Original v2 experiment. As of 2026-08-02; original source statement. ^c2imp20261015-45-f1

- Main defended runs use an "auto-consent stub": confirmations execute, with effects scored separately from autonomous violations (Appendix D.4). Original v2 protocol. As of 2026-08-02; original source statement. ^c2imp20261015-45-f2

## Views

Authors favor original-request authorization over chain-carried narrowing (§5). Controlled comparison, not proof of live refusal persistence or universal architecture superiority. ^c2imp20261015-45-v1

## Summary

Undefended hierarchy unauthorized-action task rates average 2.7%→19.8% across five models at depths 1→3 (§5, Obs.2). Execution/completion use deterministic scoring; disclosure/constraint loss use one LLM judge. Depth covaries with handoffs/tool exposure, precluding depth-only causation. Coding, open-web and adversarial settings remain untested (§6).

## Key numbers

- The benchmark uses "600 benign productivity tasks" (abstract), synthetic environments and six model configurations; one trajectory per cell, not repeated seeds (§6; Appendix E). Original v2 experiment. As of 2026-08-02; original source statement.

- Main defended runs use an "auto-consent stub": confirmations execute, with effects scored separately from autonomous violations (Appendix D.4). Original v2 protocol. As of 2026-08-02; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2608.07556v2
