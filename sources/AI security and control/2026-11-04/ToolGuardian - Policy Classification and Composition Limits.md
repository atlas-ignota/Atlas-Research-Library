---
type: "source"
kind: "paper"
title: "ToolGuardian: Declarative Security for AI Agent-Tool Interactions"
author: ["Ravindran, Arun","Deochake, Saurabh"]
issued: "2026-07-23"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.21835"
doi: "10.48550/arXiv.2607.21835"
arxiv: "2607.21835"
accessed: "2026-11-04"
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

# ToolGuardian: Declarative Security for AI Agent-Tool Interactions

**Provenance.** Imported from dot escher 2026-11-04/ToolGuardian - Policy Classification and Composition Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2607.21835v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "co-designed with the policy rules" (§VIII-C Runtime enforcement). Curated small catalog; prose says20/20 classifications for3 fully specified realizations. Validates specification-implementation agreement rather than deployment-scale coverage. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "determinism is not the same as correctness" (§IX-E limitations). Complete/mispecified policies and observations can still be wrong; deterministic enforcement does not prove sound authorization. Numeric ablation row not newly checked. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The checked passages do not establish effects stopped at external sinks, credential revocation or freedom from missing compositional cases. ^v1

## Summary

ToolGuardian expresses tool-access decisions through a structured declarative policy and compares ASP, heuristic and fully specified LLM realizations. The runtime scenarios are curated with the policy rules, and the authors characterize perfect catalog agreement as specification-implementation alignment rather than deployment-scale coverage. This distinction prevents treating correct labels on a small designed catalog as proof of complete control over arbitrary tool use. The limitations explicitly distinguish deterministic decisions from correct policies and observations. Rich structured inputs and complete policy definitions remain assumptions. The checked passages do not establish effects stopped at external sinks, credential revocation or freedom from missing compositional cases.

## Methods and limits

Read runtime-result discussion and limitations, no code/replication or table-image validation. Draft7-vs8 composite count conflict remains unreconciled.
