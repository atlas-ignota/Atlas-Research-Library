---
type: "source"
kind: "paper"
title: "Step-Zero Attack: Agent Safety Before Observability"
author: ["Qin, Tian","Jiang, Yuhang","Chen, Junzhe","Tan, Lit Sin","Wen, Lijie"]
issued: "2026-11-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.01953"
doi: "10.48550/arXiv.2611.01953"
arxiv: "2611.01953"
accessed: "2026-11-04"
license: "arXiv perpetual, non-exclusive distribution license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Agent harness and host-side execution boundaries"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Step-Zero Attack: Agent Safety Before Observability

**Provenance.** Imported from dot escher 2026-11-04/Step Zero - Pre-observation Harm and Routed-Gate Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.01953v1).

**Who is behind it.** Researchers at Tsinghua, Harbin Institute of Technology and Sydney.

## Facts

- The source states "invoked the system unzip by its absolute path" (VII-D aligned-carrier test). One of28 cells bypassed front-end interception;all routed extraction calls stayed withinbudget. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "The guarantee is per materialization." (VII-C bounded extraction). Per-call member writes limited;multiple safe calls can exceed cumulativebudget;whole-process ledger deferred. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The work supports moving controls into unavoidable tool or lower-level boundaries, without establishing universal acquisition coverage. ^v1

## Summary

The Step-Zero study examines harm caused while an agent first processes an opaque carrier, before useful content is available for model-side judgment. Its proposed extraction gate counts produced bytes and stages writes before commit. The guarantee is per call: multiple individually bounded calls can exceed a total workspace budget, and cumulative accounting is left to deployment. An aligned-carrier experiment exposes an enforcement gap when an agent invokes system unzip through an absolute path, bypassing the front-end. The prototype also reads its budget from an environment the agent could change. The work supports moving controls into unavoidable tool or lower-level boundaries, without establishing universal acquisition coverage.

## Methods and limits

Prototype environmentbudget overridable by agent;network-write enforcement future work;measured4MiB threshold is not observed deployed disk exhaustion.
