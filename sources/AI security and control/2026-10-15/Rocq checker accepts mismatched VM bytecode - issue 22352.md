---
type: source
kind: webpage
title: "coqchk -bytecode-compiler yes accepts a proof of False from a .vo with mismatched VM bytecode"
author: ["Gross, Jason"]
issued: 2026-08-18
publisher: "Rocq official issue tracker"
link: "https://github.com/rocq-prover/rocq/issues/22352"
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

# coqchk -bytecode-compiler yes accepts a proof of False from a .vo with mismatched VM bytecode

## Provenance
Original issue’s reproduction, observed output and scope read; cross-checked the official critical-bugs catalogue and linked fix #22353.

## Who is behind it
Filed autonomously by Claude on Gross’s behalf. Catalogue credits Claude Opus/Fable, fix by Archana Burra, reproduction by Gross; first-party tool records.

## Facts
- Splicing two honest builds’ body/VM segments yields a false theorem accepted with -bytecode-compiler yes: "Modules were successfully checked" (Observed). Original reproduction, 2026-08-18. ^f1
- Default rechecking rejects it: "Fatal Error: Type error: ActualType" (Observed). This is a crafted-file, nondefault-option attack, not ordinary compiler output. Original reproduction, 2026-08-18. ^f2
- The catalogue records affected 8.20–9.3 and fix 9.4: "recompiling the bytecode" (Deserialization). Original maintenance record, accessed 2026-10-15. ^f3

## Views
- Library inference: auxiliary compiled representations must be bound to checked bodies; an axiom audit cannot repair a faulty conversion engine. ^v1

## Summary
The checker checked bodies but trusted separate serialized executable bytecode for conversion.

## Key numbers
- One nondefault checker flag; catalogue range 8.20–9.3.

## Methods and limits
Published script not rerun. Issue milestone 9.2.1 differs from catalogue fix label 9.4; backport availability not established.
