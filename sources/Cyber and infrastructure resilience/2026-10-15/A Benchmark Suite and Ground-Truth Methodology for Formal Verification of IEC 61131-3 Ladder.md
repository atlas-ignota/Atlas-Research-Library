---
type: "source"
kind: "paper"
title: "A Benchmark Suite and Ground-Truth Methodology for Formal Verification of IEC 61131-3 Ladder Diagram Programs"
author: ["Dantas, Pierre","Cordeiro, Lucas","Junior, Waldir"]
issued: "2026-07-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.18994"
arxiv: "2609.18994"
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

# A Benchmark Suite and Ground-Truth Methodology for Formal Verification of IEC 61131-3 Ladder Diagram Programs

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** University of Manchester; Federal University of Amazonas

## Facts

- Injected malicious variants add scan nontermination while leaving valve/pump functional logic untouched;ordinary interlock safety would miss this property failure. Source text: "functional logic" (§5,ground-truth construction/mutation discussion). source edition 2026-07-17; original documented statement; checked 2026-10-15. ^c2i-20261015-175-f1
- Of83variants,the frontend accepts45;43match recorded verdicts and two are unknown. Remaining38do not run,so disagreement-free accepted results are not full coverage. Source text: "zero disagreements" (§§6.1–6.2). source edition 2026-07-17; original documented statement; checked 2026-10-15. ^c2i-20261015-175-f2

## Views

Dantas, Cordeiro and Junior favor explicit verdict provenance (§8). Moderate weight; cross-tool agreement is not universal ground truth. ^c2i-20261015-175-v1

## Summary

Labels use construction, mutation or audited consensus. nuXmv checks 21/50 benchmarks, including 24 interlock variants (§§6.3–6.5).

## Key numbers

- Of83variants,the frontend accepts45;43match recorded verdicts and two are unknown. Remaining38do not run,so disagreement-free accepted results are not full coverage. (§§6.1–6.2).

## Methods and limits

Timer semantics change verdicts; serialization alone cannot normalize them (§6.2). Most tasks test one property; 31/50 programs are authored (§7). Shared translations and author-selected properties limit independence. No plant commissioning evidence.

Read mutation/property rationale,acceptance/results and format/semantics limits;no tool-run replication.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. HTML explicitly displays17Jul2026 despite2609identifier. Retain date discrepancy;use root bib issued field if successful and reconcile before asserting a publication chronology.

## Versions and access

- https://arxiv.org/html/2609.18994v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/Ladder Diagram Benchmark Suite - Property Choice and Ground-Truth Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Interlock safety misses injected scan nontermination: "functional logic" remains "untouched" (§5). As of 2026-07-17; original source statement. ^c2imp20261015-47-f1

- Of 83 variants, 45 accepted: 43 match, 2 unknown; "zero disagreements" (§6.1) does not mean full coverage. As of 2026-07-17; original source statement. ^c2imp20261015-47-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://arxiv.org/html/2609.18994v1
