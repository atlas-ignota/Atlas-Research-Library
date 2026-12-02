---
type: "source"
kind: "paper"
title: "Policies Permitting LLM Use for Polishing Peer Reviews Are Currently Not Enforceable"
author: ["Saha, Rounak","Juneja, Gurusha","Chaudhuri, Dayita","Sajeevan, Naveeja","Shah, Nihar B","Pruthi, Danish"]
issued: "2026-03-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.20450"
arxiv: "2603.20450"
tier: 1
bib: "verified"
license: "CC BY 4.0"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI peer-review policies, detected use and submission outcomes"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Policies Permitting LLM Use for Polishing Peer Reviews Are Currently Not Enforceable

**Provenance.** Primary detector critique found by forward searching; read v2 (2026-06-23), especially §§3–4, Appendix B/C and limitations. Helper bibliography matches; arXiv licence verified. V1 HTML differs from current PDF; this note uses v2. Polishing-only peer review policies and detector errors - Full text

**Who is behind it.** IISc, UCSB and CMU authors. Shah is ICML's integrity chair; NSF/ONR support and some Pangram Academic Plan API support are disclosed.

## Facts

- The simulated corpus totals 50,156 reviews: "Including 2000 humanized reviews" (§3, p. 7). The preceding 48,156 total excludes 2,000 humanized reviews. Original construction, v2. ^f1
- Human-authored AI-polished reviews receive AI-only labels at "3.1% and 3.4%" for Pangram and GPTZero in the hard subset (§4.1, p. 7, prose). Mixed is treated as nonpositive. Original experiment, v2; the page was rendered. ^f2
- Pangram labels "92.6%" of reviews expanded from human key points AI-generated (§4.1, p. 7), despite human input. Original experiment, v2. ^f3

## Views

- Authors argue the ICLR fully-generated estimate can include mixed authorship and that current detectors cannot reliably enforce polishing-only rules. ^v1

## Summary

Historical human reviews are transformed under multiple controlled collaboration workflows. Tests distinguish unassisted human text, polishing, generation and humanized output; they are not a new audit of actual ICLR review authorship.

## Key numbers

- See Facts; tested Pangram 3.0 is dated 03.01.26 (Appendix C.1), not necessarily November's beta.

## Methods and limits

- Historical-review training contamination is possible; prompts and model versions constrain transfer. Grammarly-style edits yielded no AI-only flags in a small additional test (Appendix B).
