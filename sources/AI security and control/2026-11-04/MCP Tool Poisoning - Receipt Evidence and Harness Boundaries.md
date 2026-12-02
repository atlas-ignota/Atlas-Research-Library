---
type: "source"
kind: "paper"
title: "MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study"
author: ["Shaikh, Farooq","Montaruli, Biagio"]
issued: "2026-11-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.03555"
doi: "10.48550/arXiv.2611.03555"
arxiv: "2611.03555"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study

**Provenance.** Imported from dot escher 2026-11-04/MCP Tool Poisoning - Receipt Evidence and Harness Boundaries.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.03555v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "returns a stub without performing an HTTP request" (§6.3, corrected-oracle discussion). 1067 positives call a malicious-server stub;290 file-read positives have no network;14 violate allowlist. A dispatched call is not necessarily external transfer. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "not the transport mechanism itself" (§5.3, orchestrator/scenario construction). Four transport-labelled scenarios exercise social-engineering claims, not network-level transport; matrix12x18x45=9720 cells. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The authors also state that unpoisoned task completion was not measured, limiting conclusions about utility costs and error attribution. ^v1

## Summary

The cross-framework study separates different evidence levels behind an attack-success label. Its corrected oracle requires a canary receipt or a canary-bearing dispatched call, but many dispatch cases cannot produce an external receipt: some are local file reads, while others invoke tools on the malicious server that return stubs. Several transport-named scenarios likewise test persuasive descriptions rather than the actual transport mechanism. These boundaries make the measurements useful for comparing harness behavior without equating every positive with realized external exfiltration. The authors also state that unpoisoned task completion was not measured, limiting conclusions about utility costs and error attribution.

## Methods and limits

Read scenario, oracle and limitations text; no raw logs, disclosure correspondence, code, numeric-table images or replication.
