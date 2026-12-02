---
type: source
kind: "paper"
title: "Compiler Fuzzing in Continuous Integration: A Case Study on Dafny"
author: ["Boonriong, Karnbongkot","Zetzsche, Stefan","Donaldson, Alastair F."]
issued: "2025-03-31"
publisher: "2025 IEEE Conference on Software Testing, Verification and Validation (ICST)"
link: "https://doi.org/10.1109/ICST62969.2025.10988954"
doi: "10.1109/icst62969.2025.10988954"
license: "CC BY 4.0 for Imperial repository accepted manuscript; author-site edition carries IEEE restrictions"
tier: 1
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Compiler Fuzzing in Continuous Integration: A Case Study on Dafny

## Provenance
[Author PDF](https://www.doc.ic.ac.uk/~afd/papers/2025/ICST-Industry.pdf), §§III–V, and Imperial’s CC-BY accepted manuscript read. DOI verified. The browser encountered a bot check, but fetch-source successfully downloaded the [repository manuscript](https://spiral.imperial.ac.uk/bitstreams/360190c8-44cc-418c-af1c-e5b121b3dce9/download). The author-site edition has IEEE redistribution restrictions; the full text below uses the separately licensed accepted edition.

## Who is behind it
Imperial researchers and AWS collaborator; EPSRC/Amazon support. Authors helped deploy the evaluated framework.

## Facts
- Live deployment found "three previously-unknown bugs" confirmed by Dafny developers (§IV-C). Original experience report, 2025. ^f1
- Historical evaluation reliably found4/20 selected bugs across10 repetitions within 30minutes; two more appeared in at least five repetitions within 90minutes (§V-A: "4 out of 20"). Original experiment, 2025. ^f2

## Views
- Authors recommend bounded per-PR fuzzing alongside regression tests and warn that immature backends produce unhelpful failures (§§IV–V). Qualitative advice. ^v1

## Summary
CompFuzzCI connects fuzzing, deduplication, minimization and bisection with a compiler's PR workflow.

## Key numbers
Three new reports;4/20 reliably detected historical targets (§§IV–V).

## Methods and limits
Differential execution plus a fuzzer interpreter; selected historical bugs, not a production incidence rate. Live rollout and retrospective simulation are different evidence. No source-to-SMT certification.
