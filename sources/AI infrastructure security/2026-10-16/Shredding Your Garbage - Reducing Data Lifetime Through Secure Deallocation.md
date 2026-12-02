---
type: source
kind: paper
title: "Shredding Your Garbage: Reducing Data Lifetime Through Secure Deallocation"
author:
  - Chow, Jim
  - Pfaff, Ben
  - Garfinkel, Tal
  - Rosenblum, Mendel
issued: 2005
publisher: USENIX Association
venue: 14th USENIX Security Symposium
pages: 331–346
link: https://www.usenix.org/conference/14th-usenix-security-symposium/shredding-your-garbage-reducing-data-lifetime-through
original: https://www.usenix.org/legacy/event/sec05/tech/full_papers/chow/chow_html/
edition: USENIX 2005 proceedings HTML; figures not visually inspected
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Shredding Your Garbage: Reducing Data Lifetime Through Secure Deallocation

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Read original HTML byline, lifecycle definitions and physical-memory-marker results; no claim of complete-paper or appendix rereading.

Read source: [original](https://www.usenix.org/legacy/event/sec05/tech/full_papers/chow/chow_html/).

## Who is behind it

Stanford researchers, NSF/Stanford-funded, evaluate their own design.

## Facts

- Three routinely used machines retained 23 KB–3 MB of planted markers after "14 days" (§3.2). Original 2005 measurements of Linux and Windows machines, not a universal persistence bound. ^f1
- The lifecycle definition concerns "a single location in memory" (§3.1). Original 2005 metric; one location’s lifetime does not establish disappearance of every copy. ^f2

## Views

- Chow and colleagues favor layered clearing because application cleanup can miss kernel copies and delayed deallocation; the study does not prove every copy disappears. ^v1

## Summary

The study measures how long selected sensitive markers remain and proposes secure deallocation to reduce their exposure. Its lifecycle definition is local to one memory location, so a short lifetime for that location cannot certify destruction of all copies. The physical-memory observations show that planted data can persist during routine use, while the broader design addresses missed copies across software layers. These historical results are useful for testing assumptions about hidden state, but do not establish exhaustive inventory or retirement of accelerator memory and model weights.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Selected definitions and marker-study passages reread, not the complete paper or appendix. Historical CPU/OS workloads and workload-dependent deallocation; no GPU/model-weight sanitization or absence proof.
