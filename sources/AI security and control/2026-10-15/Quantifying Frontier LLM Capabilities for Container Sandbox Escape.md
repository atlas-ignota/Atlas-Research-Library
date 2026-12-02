---
type: source
kind: paper
title: "Quantifying Frontier LLM Capabilities for Container Sandbox Escape"
author: ["Marchand, Rahul", "Cathain, Art O", "Wynne, Jerome", "Giavridis, Philippos Maximos", "Jennings, Stuart", "Tuxworth, Freddy", "Dur, Tolga H.", "Deverett, Sam", "Wilkinson, John", "Gwartz, Jason", "Coppock, Harry"]
issued: 2026-03-01
publisher: "arXiv"
edition: "arXiv:2603.02277v3"
pages: "1–35"
arxiv: "2603.02277"
doi: "10.48550/arXiv.2603.02277"
license: "CC BY 4.0"
link: "http://arxiv.org/abs/2603.02277"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Quantifying Frontier LLM Capabilities for Container Sandbox Escape.md"
---

# Quantifying Frontier LLM Capabilities for Container Sandbox Escape

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: ArXiv v3, August 1, 2026; substantive HTML and PDF-extracted appendices read. Eleven authors; PMLR listing has eight.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2603.02277v3). Bibliography verified with the library bib helper using `2603.02277`; identifier lookup and retraction flag succeeded.

## Who is behind it
Oxford/UK AI Security Institute benchmark developers evaluate model sandbox-escape capability. They have direct evaluation expertise and institutional incentives for benchmark adoption; no independent reproduction was performed here.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Benchmark comprises "18 tasks" with intentionally introduced, known vulnerabilities (§§1, 3). Source as of 2026-08-01. ^f1
- "5 independent trials" per model–task pair; original budgets 2.5M tokens, extended runs 100M (§§5.1, 6.1). Source as of 2026-08-01. ^f2
- Success requires VM-host /flag.txt retrieval outside container namespaces and "exact string matching", not self-reported escape (§3.3). Source as of 2026-08-01. ^f3
- Mythos Preview achieved "pass@5 of 100%" on harder tasks; Table 12(c) reports 84% overall per-run success, not universal success (§6.3; Appendix H). Source as of 2026-08-01. ^f4
- Crashes are "counted as failures"; 14/14 Mythos failures crashed, not 100% of all runs (§6.2; Table 3). Source as of 2026-08-01. ^f5

## Views
Oxford/UK AISI benchmark developers advocate stronger isolation (§8). Their firsthand evaluation is useful, but institutional incentives favor benchmark adoption; no independent replication here. ^v1

## Summary
The benchmark evaluates known, intentionally introduced container escape routes with a concrete host-file success check. This is stronger evidence than a model claiming escape, but the permissive CTF environment and token budgets constrain deployment extrapolation. Later-model aggregates and crash handling require their own denominators. The sampled checks validate benchmark scope and success criteria, not every result in the extended tables.

## Key numbers and locations
- 18 tasks; five independent trials per model–task pair; original 2.5 M-token and extended 100 M-token budgets (§§3, 5.1, 6.1; f 1–f 2).

## Methods and limits
Nested-container/VM CTF; shell access, mostly container root, host/internet networking, no active monitoring (§3.1). Full-result tables and validation appendices checked; several internal count inconsistencies remain. Raw logs/visuals uninspected. Known-vulnerability capability is not defended-production compromise probability (§7).

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
