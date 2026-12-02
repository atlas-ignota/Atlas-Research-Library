---
type: source
kind: webpage
title: "SafeVerify"
author: ["LeanstralSafeVerify contributors","Mistral AI"]
publisher: "mistralai/LeanstralSafeVerify"
link: "https://github.com/mistralai/LeanstralSafeVerify/blob/main/README.md"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SafeVerify

## Provenance
Repository README read, including usage, checking scope and excluded features. No publication date displayed.

## Who is behind it
Maintainers of a script hosted by Mistral; code adapted from lean4checker. Project usage claims are first-party, not independent security findings.

## Facts
- For target declarations, it checks "same name, kind (def / theorem) and type" (List of checks); fixed definition bodies must match, with exceptions for sorry-dependent holes. Original documentation, accessed 2026-10-15. ^f1
- It replays proofs and permits only three standard axioms, but "not the imports" (List of checks). Partial/unsafe definitions are rejected; implemented_by, extern and noncomputable need other checks. Original documentation, accessed 2026-10-15. ^f2
- Maintainers report use by "PutnamBench's official leaderboard" for some submissions (introduction). Original usage claim, accessed 2026-10-15; not independently corroborated here. ^f3

## Views
- Maintainers favor target comparison and replay over compiler status alone. ^v1

## Summary
A concrete acceptance tool catches altered/missing declarations and forbidden assumptions, while retaining import and executable-correspondence boundaries.

## Key numbers
- Three allowed axioms; per-file replay by default.

## Methods and limits
README-level review only; no exploit corpus run. Hole exceptions can permit changes to callers depending on incomplete functions.
