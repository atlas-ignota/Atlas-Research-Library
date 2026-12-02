---
type: "source"
kind: "paper"
title: "WebMCP-Phalanx: Enforcing and Characterizing Trust Boundaries for Browser-Integrated LLM Agents"
author: ["Lee, Lin-Fa","Chang, Yi-Yu","Yu, Chia-Mu","Yeh, Kuo-Hui"]
issued: "2026-08-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.24017"
doi: "10.48550/arXiv.2608.24017"
arxiv: "2608.24017"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["MCP tool-server security and registry trust"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# WebMCP-Phalanx: Enforcing and Characterizing Trust Boundaries for Browser-Integrated LLM Agents

**Provenance.** Imported from dot escher 2026-11-04/WebMCP-Phalanx - Ownership Is Not Attribution or Prevention.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2608.24017v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "continuous possession, not identity" (4.1 capability ownership). A malicious registrant with the relevant capability may retain ownership integrity; cryptographic possession does not establish personal identity or trustworthiness. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "emulated rather than natively implemented" (7 limitations). The JavaScript polyfill emulates API-surface integrity and script-provenance assumptions; observations after execution cannot prevent its first effects. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Benchmark claims should remain conditional on those implementation assumptions rather than becoming a general browser security guarantee. ^v1

## Summary

WebMCP-Phalanx combines browser-side capability ownership and lifecycle handling with privileged and quarantined agents performing semantic inspection. The paper makes a useful distinction: capability ownership proves continued possession, not the identity or trustworthiness of the registrant, so malicious same-origin scripts can still own their tools. Its reference implementation is a JavaScript polyfill that emulates native assumptions about API integrity and script provenance. Runtime observation occurs after execution and cannot prevent an initial violation's side effects. The design therefore separates ownership, content inspection, lifecycle invalidation and intervention. Benchmark claims should remain conditional on those implementation assumptions rather than becoming a general browser security guarantee.

## Methods and limits

No artifacts, adaptive-attack results or table alignment independently tested. Capability possession establishes neither identity attribution nor comprehensive prevention.

**Import corrections.** The original HTML byline includes Chia-Mu Yu; preserve the complete four-author byline.
