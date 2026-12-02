---
type: "source"
kind: "paper"
title: "Factor(U,T): Controlling Untrusted AI by Monitoring their Plans"
author: ["Lip, Edward Lue Chee","Channg, Anthony","Kim, Diana","Sandoval, Aaron","Zhu, Kevin"]
issued: "2025-12-12"
publisher: "arXiv"
link: "https://arxiv.org/abs/2512.14745"
arxiv: "2512.14745"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI control protocols and their limits"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# Factor(U,T): Controlling Untrusted AI by Monitoring their Plans

**Provenance.** Dot draft checked against [arXiv v1](https://arxiv.org/html/2512.14745v1), especially Setting, Results and Discussion. The bibliography helper's title matches. Workshop acceptance was asserted in the draft but is not retained: this run did not verify that status.

**Who is behind it.** The author block lists Algoverse AI Research, Colorado State University and Orange Coast College; its institution mapping is unclear in extracted HTML. Algoverse supplied compute/support. The authors evaluate their own protocols.

## Facts

- Plan-only monitoring reports "AUROC 0.52", versus 0.96 for full-code and child-implementation monitoring (Results, Protocol Comparison). The task is classifying attack-policy versus honest-policy outputs (Setting, Metrics). As of 2025-12-12 v1; original BigCodeBench experiment, not a measured incident rate. ^f1
- One percent of tasks are audited and assumed "perfectly inspected" (Setting, Rules and Restrictions). Safety is estimated by bootstrapping simulated episodes (Metrics). As of v1; original modeling assumptions, not observed deployment survival. ^f2
- Optimization used "only two iterations" and the child-implementation protocol received fewer red-team iterations (Discussion, Limited Attack Optimization; Implementation Maturity). The paper also reports an attack-clustering limitation and inability to afford frontier models. As of v1; original experimental limits. ^f3

## Views

- Lip and colleagues interpret the discrimination gap as an architectural disadvantage of decomposition-only monitoring. Their evidence supports a context-related concern under these protocols; the unequal trust placement and optimization effort weaken a clean causal claim that monitor visibility alone caused the difference. ^v1

## Summary

The paper compares designs that divide code generation between trusted and untrusted components. In the headline comparison, monitoring abstract plans discriminates poorly, while inspecting concrete implementations discriminates much better. The reported outcome is attack-versus-honest classification in a coding benchmark, with separate simulated episode safety estimates.

The distinction between empirical output classification and modeled deployment safety is central. The latter assumes perfect inspection for the small audit budget. The comparison also changes more than visible context: which component is trusted, where an attacker can act and how much optimization each attack receives vary. The authors disclose a small capability gap between their models and limited red-teaming resources. Their results therefore provide a useful warning about plan-only supervision without establishing that improved plan monitoring is impossible or that any protocol is safe against frontier adversaries.

## Key numbers

- AUROC 0.52 versus 0.96/0.96; 1% auditing; two optimization iterations (f1–f3).

## Methods and limits

Read primary methods/results/limitations. No plot-value extraction, code execution or independent replication; no operational attack instructions retained.
