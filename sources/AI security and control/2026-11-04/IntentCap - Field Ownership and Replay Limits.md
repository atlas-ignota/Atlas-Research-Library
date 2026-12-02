---
type: "source"
kind: "paper"
title: "LLM Agent Capabilities Should Follow Task Intent and Context Source"
author: ["Zheng, Yusheng","Zhang, Wenhui","Mao, Yu"]
issued: "2026-09-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.14631"
doi: "10.48550/arXiv.2609.14631"
arxiv: "2609.14631"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Commit-time authorization for AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# LLM Agent Capabilities Should Follow Task Intent and Context Source

**Provenance.** Imported from dot escher 2026-11-04/IntentCap - Field Ownership and Replay Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2609.14631v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "before a side effect commits" (2, commit interface and enforcement). Every adapter must check_and_consume accepted lease; intent issuer/source labeler/checker/enforcement are TCB. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "0 unsafe accepts across 3,746 security-sensitive events" (3 RQ1). Replayed events from AgentDojo, MCPTox, InjecAgent and tau2; 3813 benign proxy reference actions and2554/2556 applicable checks. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: End-to-end attack outcomes, live enforcement latency and adaptive attacks on labeling or lease generation are deferred, so the evaluation does not establish deployed containment. ^v1

## Summary

IntentCap proposes assigning each capability field to its authorized context source, separating user intent, workflow instructions, schemas and runtime data. An untrusted compiler proposes leases, while trusted labeling and deterministic checks decide whether a lease narrows the user's authority. Adapters must consume the checked lease before committing side effects. The paper reports zero unsafe accepts across 3,746 replayed sensitive events, alongside benign proxy checks, and applies one interface to several enforcement points including OS-monitor replay. These are bounded replay results. End-to-end attack outcomes, live enforcement latency and adaptive attacks on labeling or lease generation are deferred, so the evaluation does not establish deployed containment.

## Methods and limits

Replay evaluation; end-to-end attack success, latency, adaptive labeling and lease generation explicitly future work.
