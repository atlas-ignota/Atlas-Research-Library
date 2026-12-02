---
type: "source"
kind: "paper"
title: "VERA: Authority-Preserving Edge Revocation for Federated AI-Agent Workflows"
author: ["Liu, Lifei","Yu, Haoran","Jiang, Xiaochong"]
issued: "2026-08-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.30091"
arxiv: "2608.30091"
license: "CC BY 4.0"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# VERA: Authority-Preserving Edge Revocation for Federated AI-Agent Workflows

## Provenance

Imported from `dot escher 2026-10-14/VERA - Authority-Preserving Edge Revocation for Federated AI-Agent Workflows.md`. Two quoted fact blocks were checked against [arXiv v1, 2026-08-30](https://arxiv.org/html/2608.30091v1). The importer read the cited passages.

## Who is behind it

All three authors identify themselves as independent researchers. They present an unreviewed preprint and evaluate their own prototype; the inspected evidence is deterministic framework replay and graph analysis, without provider adoption or independent runtime testing.

## Facts

- Revocation correctness concerns the "observed, authenticated graph" (§III-D). Propagation freshness and Byzantine deployers signing conflicting evidence are outside the demonstrated guarantee. Original design assumptions, 2026-08-30. ^f1

- Trace-replay topology claims use "25 workflow/input cells" as clusters (§VI-D); 20 repeats per cell produced 500 traces. Original author experiment in v1, 2026-08-30. Repetition tests stability, rather than supplying 500 independent topologies. ^f2

## Views

Liu and colleagues recommend native batch edge-revocation targets because unioning individually exact single-edge targets can miss jointly dependent descendants (§VI-C). This is a conditional correctness result; the stated graph/evidence premises constrain its operational weight. No general stop-latency confidence is supplied. ^v1
