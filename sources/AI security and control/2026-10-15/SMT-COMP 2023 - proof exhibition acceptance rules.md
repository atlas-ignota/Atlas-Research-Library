---
type: source
kind: webpage
title: "Proof Exhibition Track"
author: ["SMT-COMP organizers"]
issued: 2023
publisher: "SMT-COMP"
link: "https://smt-comp.github.io/2023/proof-track.html"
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

# Proof Exhibition Track

## Provenance
Official 2023 proof-track rules read in full.

## Who is behind it
Competition organizers define acceptance outputs; participating teams supply their own solver and checker. An expert panel is planned, not a demonstrated adversarial evaluation.

## Facts
- A checker must bind the proof to the input: "the formula that was proved corresponds to the benchmark given" (Evaluating the Results). Original rules, 2023. ^f1
- The protocol distinguishes valid, invalid and "holey" proofs; holes are unchecked steps (Proof Checker Script). Exact key description: "holes: number of unchecked axioms or rewrite rules" (Key-Value Pairs). Original rules, 2023. ^f2
- It is a "non-competitive" track with no score and a twenty-minute combined solver/checker limit (Evaluation; Time Limit). Original rules, 2023. ^f3

## Views
- Organizers make checker soundness a central judging criterion; providing a checker alone is not a guarantee. ^v1
