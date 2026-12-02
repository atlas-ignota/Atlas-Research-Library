---
type: "source"
kind: "paper"
title: "SPIDES: Information-Flow Control for Browser Agents"
author: ["Zverev, Egor","Kim, Juhee","Trampert, Leon","Köpf, Boris","Kolluri, Aashish","Tople, Shruti","Zanella-Béguelin, Santiago"]
issued: "2026-10-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.24277"
doi: "10.48550/arXiv.2610.24277"
arxiv: "2610.24277"
original: "https://arxiv.org/html/2610.24277v1"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SPIDES: Information-Flow Control for Browser Agents

**Provenance.** Imported from dot escher's SPIDES - Browser IFC Depends on Labels and Approval.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected v 1 main text and evaluation/setup/label passages; no complete appendix reading. Import qualifications: Omit draft 0% ASR/table numerics without aligned-table check. Ideal approval is evaluation assumption, not an observed human result. Avoid treating origin-level IFC as full rogue-agent containment.

**Who is behind it.** Microsoft, ISTA and CISPA researchers evaluate their own browser-agent IFC design. Affiliations checked; funding not checked.

## Facts

- The implementation uses 16 of Playwright's 23 core tools; excluded tools include GUI and file upload. Exact excerpt: "We use 16 of Playwright’s 23 core tools" (§4 implementation, tool coverage paragraph). As of 2026-10-16 v 1; Original implementation scope. ^f1
- Evaluation uses five LLMs and five benchmark repetitions while assuming an ideal human approval decision-maker. Exact excerpt: "We assumed an ideal human user who can distinguish benign approval requests from unsafe ones." (Evaluation setup before Utility evaluation; line break normalized in excerpt). As of 2026-10-16 v 1; Original evaluation assumptions, not measured human reliability. ^f2

## Views

- SPIDES authors: Element labels, context masking and tool gates can enforce browser-agent information-flow policies. Reasoning: Tracks trusted/untrusted content and readers across browser observations and actions. Confidence/limits: Conditional on trusted origin/element labels and approval assumptions. ^v1

## Summary

SPIDES supplies information-flow control for browser-use agents using operator-provided DOM labels, masked observations and tool gates. The implementation covers sixteen of twenty-three Playwright tools. Evaluation repeats a controlled MicroNet benchmark across five models and assumes an ideal human approving only benign requests. Trusted-site elements lacking annotations default to Trusted/Public, so label maintenance and origin choices are material requirements. The design addresses prompt-injection flows within its browser model; it does not independently establish all browser, backend or same-origin confidentiality guarantees.

## Key numbers

- The implementation uses 16 of Playwright's 23 core tools; excluded tools include GUI and file upload. (§4 implementation, tool coverage paragraph).

## Methods and limits

Metadata/affiliations/licence, label generation, tool coverage, setup and limitations prose checked. Detailed ASR/utility tables and figures not independently aligned. No artifacts or replication.

## Other versions and related editions

- https://arxiv.org/abs/2610.24277v1
