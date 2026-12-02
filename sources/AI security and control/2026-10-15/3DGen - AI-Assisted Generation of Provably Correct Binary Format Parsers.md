---
type: "source"
kind: "paper"
title: "3DGen: AI-Assisted Generation of Provably Correct Binary Format Parsers"
author: ["Fakhoury, Sarah","Kuppe, Markus","Lahiri, Shuvendu K.","Ramananandro, Tahina","Swamy, Nikhil"]
issued: "2024-04-16"
publisher: "arXiv"
doi: "10.48550/arXiv.2404.10362"
arxiv: "2404.10362"
link: "https://arxiv.org/abs/2404.10362"
edition: "arXiv v2, May 6, 2024; HTML edition"
license: "CC BY 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/abs/2404.10362v2"
---

# 3DGen: AI-Assisted Generation of Provably Correct Binary Format Parsers

**Provenance.** Imported from Escher’s dot draft (3DGen - Verified Parsers and the Specification-Oracle Gap.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2404.10362v2); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked §II, §§IV-B–V-C and conclusion against arXiv v2 HTML. No code/proof audit or proceedings comparison. The dot's full-read and Microsoft-listing claims are prior-work statements, not this importer's reading scope.

## Who is behind it

Microsoft Research authors evaluating their own synthesis framework and tooling.

## Facts

- EverParse generates "memory safe" C conforming to AI-produced format specifications; the specifications require audit (§II). As of 2026-10-15; original source account/analysis. ^f1
- With five initial attempts per protocol, 9/20 protocols yielded passing candidates. After "two authors" manually reconciled test labels against RFCs, with reruns where needed, all 20 yielded candidates passing adjusted tests (§§IV-B,V-A; Table II). As of 2026-10-15; original source account/analysis. ^f2
- Among eight protocols yielding multiple passing candidates, seven had "semantically distinct specifications" (§V-B; Table IV). As of 2026-10-15; original source account/analysis. ^f3
- Comparing seven handwritten references uncovered "three bugs"; authors report merged corrections. Generated specifications for two other protocols missed constraints (§V-C; Table V). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors favor analyzable intermediate languages and human intent refinement. Their constructive results support that workflow, not unattended correctness from prose. ^v1

## Summary

3DGen combines LLM-generated binary-format specifications with symbolic tests and verified C generation. Its protocol experiments show how these tools can expose mismatches in both generated and handwritten specifications, while manual test-label reconciliation remains necessary to establish intended behavior.

## Key numbers

9/20 protocols initially passed; all 20 after relabeling and reruns where necessary (§V-A, Table II; f2).

## Methods and limits

GPT-4-32k, temperature 1, fifteen-refinement cap; Wireshark-labeled real/synthetic packets. Tests depend on candidate specifications and labeler behavior. Parser-format guarantees do not establish complete protocol security or intended semantics.
