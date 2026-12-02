---
type: "source"
kind: "paper"
title: "ESBMC-PLC: Formal Verification of IEC 61131-3 Ladder Diagram Programs Using SMT-Based Model Checking"
author: ["Dantas, Pierre","Cordeiro, Lucas","Junior, Waldir"]
issued: "2026-06-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.15461"
doi: "10.48550/arXiv.2606.15461"
arxiv: "2606.15461"
accessed: "2026-10-15"
license: "CC BY4.0"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ESBMC-PLC: Formal Verification of IEC 61131-3 Ladder Diagram Programs Using SMT-Based Model Checking

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** University of Manchester; Federal University of Amazonas

## Facts

- Table10 counts CS10/CS11 in seven SAFE programs;§11.1 says graphical programs contain no emitted rung assignments,only assertions over zero-initialized variables. Source text: "trivially safe rather than genuinely sound" (§11.1;Table10). source edition 2026-06-13; original documented statement; checked 2026-10-15. ^c2i-20261015-173-f1
- Timer presets are interpreted as scan-cycle counts; callers must convert IEC TIME values. The LD-to-IR translation lacks a formal equivalence proof. Source text: "not as milliseconds" (§7.3.4,Tick-model note;§1.2;§7.3.3). source edition 2026-06-13; original documented statement; checked 2026-10-15. ^c2i-20261015-173-f2

## Views

Dantas, Cordeiro and Junior claim industrial practicality (§13). Low weight for deployment readiness: their graphical-program admission contradicts headline validation. ^c2i-20261015-173-v1

## Summary

Thirteen programs/61 properties: nine author-constructed, two CONTROLLINO examples, two MathWorks-derived variants (§8). Table 10 reports seven k=2 SAFE verdicts, including unsupported CS10/CS11; not seven sound program proofs. Three-run medians: 30–50ms, ESBMC 7.6/Z3/Apple ARM (§8.3).

Persistent-state/nondeterministic-input translation supports conditional k-induction; bounded response remains a bounded-horizon condition, reachability uses BMC (§7.5). Four safe textual programs supply 2,000 property-checked scans, not independent translation equivalence (§8.9). No deployed-plant validation established.

## Key numbers

- Table10 counts CS10/CS11 in seven SAFE programs;§11.1 says graphical programs contain no emitted rung assignments,only assertions over zero-initialized variables. (§11.1;Table10).

## Methods and limits

Read Table10,graphical-conversion limitations,timer encoding and stated translation-proof boundary;no implementation replication.

Read Table10,graphical-conversion limitations,timer encoding and stated translation-proof boundary;no implementation replication.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. The draft's longer quote scan cycles, not as milliseconds crosses an HTML-element whitespace boundary(rendered text: scan cycles , not as milliseconds). Corrected checks[].quote uses the exact contiguous fragment not as milliseconds; meaning holds. Seven SAFE rows were independently counted in Table10.

## Versions and access

- https://arxiv.org/abs/2606.15461v1
- https://arxiv.org/html/2606.15461v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/ESBMC-PLC - Graphical Parser Gaps and Translation Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Table 10 counts CS10/CS11 among seven SAFE programs, but §11.1 calls their verification "trivially safe rather than genuinely sound": graphical rung instructions are absent. Original; June 2026. As of 2026-06-13; original source statement. ^c2imp20261015-39-f1

- PLCverif comparison is documentary: "Direct runtime comparison is not possible" (§9). Original; June 2026. As of 2026-06-13; original source statement. ^c2imp20261015-39-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://arxiv.org/abs/2606.15461v1
- https://arxiv.org/html/2606.15461v1
