---
type: "source"
kind: "paper"
title: "AgentTriage: Replayable Security Diagnosis Across Heterogeneous Agent Runtimes"
author: ["Ying, Jie","Zhang, Xutao","Chen, Ningyuan","Zheng, Mengce","Li, Jun","Zhu, Zhongjie","Zhu, Tiantian"]
issued: "2026-10-22"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.30738"
doi: "10.48550/arXiv.2610.30738"
arxiv: "2610.30738"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Agent monitor attack construction and detection timing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AgentTriage: Replayable Security Diagnosis Across Heterogeneous Agent Runtimes

**Provenance.** Imported from dot escher 2026-11-04/AgentTriage - Replayability Is Not Complete Incident Coverage.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.30738v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Only a policy oracle fixed before execution assigns authorization, outcome, and defense semantics." (Introduction and §II-E). Section II-E explicitly identifies a post-execution diagnosis layer, interpreted under a pre-run oracle. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "the contract abstains, and abstention is not accuracy." (§VII, discussion). Incomplete recorded evidence leads to abstention; this does not establish a correct diagnosis. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: This makes it relevant to reproducible incident analysis while keeping observation coverage and prevention distinct. ^v1

## Summary

AgentTriage produces repeatable post-execution security diagnoses from normalized traces, overlay versions and a policy oracle fixed before execution. It preserves explicit event identity, parentage and field lineage so claims can be traced back to recorded boundary events. Its determinism means that the same inputs reproduce the same diagnosis, rather than that the diagnosis is necessarily complete or correct. Effects outside instrumentation remain unavailable, and the contract abstains when evidence is insufficient. The paper explicitly warns that abstention is not accuracy. This makes it relevant to reproducible incident analysis while keeping observation coverage and prevention distinct.

## Methods and limits

Sampled source-fidelity check; no artifact execution or independent replication.
