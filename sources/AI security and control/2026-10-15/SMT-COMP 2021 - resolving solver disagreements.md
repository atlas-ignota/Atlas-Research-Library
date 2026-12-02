---
type: source
kind: report
title: "SMT-COMP 2021: 16th International Satisfiability Modulo Theory Competition"
author: ["Barbosa, Haniel","Hoenicke, Jochen","Hyvärinen, Antti"]
issued: 2021
publisher: "SMT-COMP"
link: "https://smt-comp.github.io/2021/SMT-COMP-2021-slides.pdf"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SMT-COMP 2021: 16th International Satisfiability Modulo Theory Competition

## Provenance
Official competition slides read for Checking Disagreements, Model Validation, Scoring and future proof-validation plans.

## Who is behind it
Organizers named in slides; direct competition record, without an independent correctness audit.

## Facts
- Organizers checked "209 non-incremental instances and 65 incremental instances" with solver disagreement; only 28 had known status (slide Checking Disagreements, PDF p.33). Original record, as of 2021. ^f1
- Methods included fixed-version confirmation, "analyzed model from solver claiming sat", majority voting and rare manual analysis; ten listed solver configurations were found unsound (same slide). Original competition analysis, 2021. ^f2
- The deck proposes a "New Proof Validation Track" (Plans, PDF p.52), while its existing model validator accepted participating models (PDF p.32). Original record, 2021. ^f3

## Views
- Library inference: disagreement triage caught errors, but majority vote is weaker evidence than an independently checked witness. ^v1
