---
type: "source"
kind: "paper"
title: "ATrust: Adaptive Trust Boundary Expansion for Securing LLM Agents"
author: ["Zhang, Xu","Lu, Zhichao"]
issued: "2026-11-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.02741"
doi: "10.48550/arXiv.2611.02741"
arxiv: "2611.02741"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ATrust: Adaptive Trust Boundary Expansion for Securing LLM Agents

**Provenance.** Imported from dot escher 2026-11-04/ATrust - Adaptive Trust Boundary Expansion for Securing LLM Agents.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.02741v1).

**Who is behind it.** City University of Hong Kong researchers evaluating their own defense.

## Facts

- The source states "through trusted tools" (2 Threat Model). Agent provider, user and third-party service providers are explicitly benign. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "60 open-ended tasks" (4.1 Benchmarks and metrics). AgentDyn has 60 tasks across Shopping/Dailylife/GitHub and 560 injection cases; benchmark not training data. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: It does not provide a deterministic authorization guarantee or establish protection when trusted components are compromised. ^v1

## Summary

ATrust progressively admits task-relevant observation segments into an agent's trusted evidence rather than treating every tool-returned instruction as authoritative. Its threat model explicitly assumes trusted tools and benign users, system providers and service providers, leaving compromised tools outside the evaluated attacker model. The evaluation includes AgentDyn's sixty tasks and560 injection cases, which are not used as training data. The authors acknowledge that adaptive manipulation remains possible despite improved benchmark results. This is a learned evidence-admission defense, so its effectiveness depends on admission training and the coverage of tasks and attacks. It does not provide a deterministic authorization guarantee or establish protection when trusted components are compromised.

## Methods and limits

Did not independently align Table1 numerical rates; AppendixE explicitly acknowledges incomplete robustness to adaptive manipulation.
