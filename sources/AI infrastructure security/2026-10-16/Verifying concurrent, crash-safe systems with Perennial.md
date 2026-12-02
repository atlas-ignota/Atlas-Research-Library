---
type: "source"
kind: "paper"
title: "Verifying concurrent, crash-safe systems with Perennial"
author: ["Chajed, Tej","Tassarotti, Joseph","Kaashoek, M. Frans","Zeldovich, Nickolai"]
issued: "2019-10-27"
publisher: "Proceedings of the 27th ACM Symposium on Operating Systems Principles"
link: "http://dx.doi.org/10.1145/3341301.3359632"
doi: "10.1145/3341301.3359632"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0/"
original: "https://people.csail.mit.edu/nickolai/papers/chajed-perennial.pdf"
---

# Verifying concurrent, crash-safe systems with Perennial

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://people.csail.mit.edu/nickolai/papers/chajed-perennial.pdf); Author-hosted SOSP 2019 paper, targeted abstract, §6.2,§9.5, conclusion. Selected reading; no independent reproduction. The read manuscript says "For all other uses, contact the owner/author(s)."; no library full text made. Helper license metadata refers to the published edition.

## Who is behind it

MIT/Boston College authors assess their framework. Funding: NSF, Google and Oracle Labs.

## Facts

- The Goose process-crash model loses heap state and file descriptors but persists all file data, relying on the surviving kernel. "All file data" (§6.2, PDF p.10, lines 866–872; next line states it is persisted). original semantic assumption, as of 2019; read edition as of 2019. ^f1
- A file-open-without-close leak escaped the proofs, whose guarantees did not cover this resource property. "a file was opened but not closed" (§9.5, PDF p.14, lines 1211–1214; next line completes 'leak'). original proof limitation observed by authors, as of 2019; read edition as of 2019. ^f2

## Views

- Chajed et al. argue modular proofs make concurrent crash-safe software tractable under the selected semantics. ^v1

## Summary

Perennial combines reasoning about concurrency, crashes and recovery in a Coq framework, with Goose translating a Go subset. The application proof depends on process-crash semantics and specification coverage. Persisted-file assumptions and an escaped resource leak bound what verified behavior establishes.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

No power-failure or hostile-deployment reproduction; benchmark and effort tables were not adopted.
