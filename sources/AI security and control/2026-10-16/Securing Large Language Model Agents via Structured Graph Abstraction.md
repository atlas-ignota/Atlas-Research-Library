---
type: "source"
kind: "paper"
title: "AgentArmor: Enforcing Program Analysis on Agent Runtime Trace to Defend Against Prompt Injection"
registry-title: "AgentArmor: Enforcing Program Analysis on Agent Runtime Trace to Defend Against Prompt Injection"
author: ["Wang, Peiran","Liu, Yang","Lu, Yunfei","Cai, Yifeng","Chen, Hongbo","Yang, Qingyou","Zhang, Jie","Hong, Jue","Wu, Ye"]
issued: "2025-08-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.01249"
pdf: "https://arxiv.org/pdf/2508.01249v3"
arxiv: "2508.01249"
accessed: "2026-10-16"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-date: "2025-11-18"
original: "https://arxiv.org/html/2508.01249v3"
---

# AgentArmor: Enforcing Program Analysis on Agent Runtime Trace to Defend Against Prompt Injection

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2508.01249v3); arXiv v3. Selected reading; no independent reproduction. Scope: Header/abstract; §III; selected §§V–VI; §VIII. Same work, arXiv 2508.01249: read v3 (November 18, 2025) is titled Securing Large Language Model Agents via Structured Graph Abstraction; current verified registry title is used above. No new-edition results are inferred. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

All authors affiliated with ByteDance; self-evaluation.

## Facts

- AgentArmor's inspector can block an action before tool execution when the annotated dependency graph violates a predefined rule. "blocks the action node" (§V-C, Violation resolution). Original source account; read edition as of 2025-11-18. ^f1
- Initial security typing depends on trusted data/tool-registry metadata; dynamically generated node types are then inferred by propagation on the reconstructed graph. "requires trusted metadata" (§V-B, Type assign). Original source account; read edition as of 2025-11-18. ^f2

## Views

- Wang et al. favor graph-based program analysis; the inferred graph remains a condition on enforcement. ^v1

## Summary

AgentArmor reconstructs an execution graph, assigns security types and checks policy rules before actions. Deterministic checks operate on metadata and inferred dependencies rather than authenticated causal provenance. The paper acknowledges that its language-model dependency reasoner can fail or be attacked.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Compromised tool backends and model poisoning excluded; no end-to-end soundness proof or artifact audit.
