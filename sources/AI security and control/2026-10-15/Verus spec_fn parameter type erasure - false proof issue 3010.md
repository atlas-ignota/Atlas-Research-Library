---
type: source
kind: webpage
title: "Two spec_fn closures that differ only in parameter type are one term, which proves false"
author: ["iainmcgin"]
issued: 2026-09-29
publisher: "Verus official issue tracker"
link: "https://github.com/verus-lang/verus/issues/3010"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Two spec_fn closures that differ only in parameter type are one term, which proves false

## Provenance
Original reproduction, encoding analysis and maintainer fix comments read; linked PR3016 also inspected.

## Who is behind it
Public contributor reports; Verus collaborator Chris Hawblitzel confirms fixes. Reporter affiliation/funding not stated.

## Facts
- A proof function with ensures false received "2 verified, 0 errors" on release 0.2026.09.27.3cf1832 (Reproduction). Original issue, 2026-09-29. ^f1
- Lambda encoding omitted binder type constraints, conflating nat/int closures; "the closures over nat and over int are the same AIR text" (Cause; identifiers rendered in prose). Original diagnosis, 2026-09-29. ^f2
- Hawblitzel reports repair by "#3016" revised by "#3040" (October 3); issue closed October 5. Original maintainer record, accessed 2026-10-15. ^f3

## Views
- Library inference: checking SMT output cannot repair an incorrect source-to-SMT encoding. ^v1

## Summary
Natural-number extensional equality was applied to integer functions differing at negative inputs; the backend proved the erroneous encoding.

## Key numbers
- Affected reproduction: 0.2026.09.27.3cf1832; fix references 3016/3040.

## Methods and limits
Published examples not rerun. No evidence this was AI reward hacking, production exploitation or a Z3 defect.
