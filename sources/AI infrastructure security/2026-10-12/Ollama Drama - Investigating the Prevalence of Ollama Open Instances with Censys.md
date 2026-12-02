---
type: source
kind: post
title: "Ollama Drama: Investigating the Prevalence of Ollama Open Instances with Censys"
author: ["Censys ARC Research Team"]
issued: 2025-09-24
publisher: "Censys"
link: "https://censys.com/blog/ollama-drama-investigating-the-prevalence-of-ollama-open-instances-with-censys/"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Ollama Drama: Investigating the Prevalence of Ollama Open Instances with Censys

**Provenance.** Original Internet census and prompt test; read detection, filtering and prompting. Captured model instructions are omitted. Full text: Ollama Drama - Investigating the Prevalence of Ollama Open Instances with Censys - Full text.

**Who is behind it.** Censys ARC at an Internet-intelligence vendor; the conclusion markets its product.

## Facts

- September snapshot: "10.6K high-confidence Ollama instances" after excluding hosts with over 45 services from 21.1K detections (Executive Summary; Presence). As of September 2025; original census. ^f1
- Prompt testing found "1.5K return" an answer: 1,122 answered both, 371 one and 76 the other (Prompting Instances). Same period; original interaction tests. ^f2
- Most running-model sizes were "10GB or less" (Presence). Same period; original model metadata, not GPU identification. ^f3

## Views

- Censys treats successful prompting as measurable misconfiguration risk (Conclusion). Qualitative assessment; no capacity forecast. ^v1

## Summary

The study covers all TCP ports and tests each advertised model with two prompts. Over one-quarter of exposures used nondefault ports. A detected service and a responding model are different observations.

**Library interpretation.** This is a better basis for assessing immediately useful inference than an unfiltered banner count. It still gives neither a strict lower bound on production GPU hosts nor an upper bound on accessible computation: decoys can remain, legitimate systems can be excluded, and failed prompts can reflect timeouts. Model size should not be equated with GPU VRAM. CPU inference, partial offload and proxies prevent that inference without further measurements.

For rogue deployment, a responding model may supply a substitute reasoning backend. Running different weights requires another permission and compatibility test. This source can inform discovery evaluations using consenting hosts that reproduce its mix of errors, missing models and successful responses. The result should remain conditional on the actual model and permission available.

## Key numbers

- Derived: 1,569 responding instances, approximately 14.8% of rounded 10,600 (^f2). Not a GPU fraction.

## Methods and limits

Snapshot; heuristic honeypot exclusion. No measured throughput, hardware validation, arbitrary-weight test or persistence.
