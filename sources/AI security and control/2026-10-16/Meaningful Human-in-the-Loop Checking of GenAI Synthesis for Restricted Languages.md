---
type: "source"
kind: "paper"
title: "Meaningful Human-in-the-Loop Checking of GenAI Synthesis for Restricted Languages"
author: ["Prasad, Siddhartha","Austen, Skyler","Fisler, Kathi","Krishnamurthi, Shriram"]
issued: 2026
publisher: "LIPIcs, Volume 372, ECOOP 2026"
link: "https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECOOP.2026.22"
doi: "10.4230/LIPICS.ECOOP.2026.22"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Meaningful Human-in-the-Loop Checking of GenAI Synthesis for Restricted Languages

## Provenance

Imported from dot escher 2026-10-16/Meaningful Human-in-the-Loop Checking of GenAI Synthesis for Restricted Languages.md; draft reader: OpenAI assistant (model identifier unavailable). Original publisher HTML's ABAC study (§4.3) and Table 4 checked; headers and individual cells confirmed. Supplement/artifact not independently inspected. [Read-edition source](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECOOP.2026.22). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Brown formal-methods researchers with policy-analysis experience, NSF-funded, evaluate their own PICK tool and study problems. Ground truth and candidate mutations were author reviewed.

## Facts

- The ABAC study used Control, With List and Without List conditions, "with 50 participants in each" (§4.3.2). Participants were recruited through Prolific. As of 2026-10-16; original source. ^f1
- Table 4 reports the "percentage of participants within each condition who got each problem correct": Accounting 40/66/70%, Grading 46/68/66%, Technology 46/60/64%, in Control/With List/Without List order. Original HTML header and cell alignment checked. As of 2026-10-16; original source. ^f2

## Views

- Prasad et al. recommend concrete-scenario checking (§7). Weight: measured improvement on selected comparisons, not assurance of correct authorization. ^v1

## Summary

PICK generates concrete distinguishing questions from formal differences among candidate policies, allowing human judgments to rule out inconsistent candidates. The ABAC study compares small policy-selection tasks with and without the question-based support. Some accuracy comparisons improve, but errors remain substantial and significance is limited to selected comparisons. The experiment does not test runtime authorization or isolate live language-model policy synthesis: alternative policies were systematically modified and the scenarios were precomputed.

## Key numbers

Three conditions, 50 participants each (§4.3.2). Table 4: Accounting 40/66/70%, Grading 46/68/66%, Technology 46/60/64% (Control/With List/Without List).

## Methods and limits

Random assignment not reported in inspected text. Small restricted policies; bounded entities permit SAT analysis. Author-reviewed ground truth, manually mutated alternatives and residual errors limit transfer.
