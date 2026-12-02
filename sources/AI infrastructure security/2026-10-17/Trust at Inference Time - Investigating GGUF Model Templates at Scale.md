---
type: "source"
kind: "post"
title: "Trust at Inference Time: Investigating GGUF Model Templates at Scale"
author: ["Hodgkinson, James"]
issued: "2026-02-19"
publisher: "Splunk"
link: "https://www.splunk.com/en_us/blog/security/gguf-llm-security-inference-time-poisoning-templates.html"
tier: 2
bib: "page"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trust at Inference Time: Investigating GGUF Model Templates at Scale

## Provenance

Primary ecosystem-inspection report found while tracing the chat-template attack. Entire article read through fetch-source; no full text reproduced because no reuse licence was observed.

## Who is behind it

Splunk security researcher James Hodgkinson; a vendor report promoting Splunk Enterprise. No independent replication or complete sampling audit here.

## Facts

- The article describes metadata ingestion from "roughly 156,000 GGUF files", reduction to around 1,200 events, then "roughly 50 unique chat templates" for inspection (From Scale to Signal). As of February 19, 2026; original inspection. Its earlier model/repository/file counts use different units. ^f1
- Comparing advertised and embedded templates found explainable formatting/runtime differences: "mismatches proved to be a useful detection signal" (So, What'd We Find?). The inspected sample yielded no identified malicious template behavior. Original observation, not exhaustive execution or proof of ecosystem absence. ^f2

## Views

- Hodgkinson calls the risk "plausible but currently unexploited" in the examined data (So, What'd We Find?). This is a bounded assessment, not an ecosystem-wide finding. ^v1

## Summary

The survey provides population evidence distinct from research attacks. Deduplication made manual template review feasible; metadata differences prompted scrutiny but did not establish malicious intent. It reports no signed-manifest test or behavioral detector-performance study.

## Key numbers

Approximately 156,000 files→1,200 events→50 templates; these are successive processing units, not three prevalence estimates.

## Methods and limits

Metadata extraction and inspection; sampling coverage, semantic evasion and full behavioral execution remain open.
