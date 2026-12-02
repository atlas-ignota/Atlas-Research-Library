---
type: source
kind: paper
title: Understanding Data Lifetime via Whole System Simulation
author:
  - Chow, Jim
  - Pfaff, Ben
  - Garfinkel, Tal
  - Christopher, Kevin
  - Rosenblum, Mendel
issued: 2004-08
publisher: USENIX Association
venue: 13th USENIX Security Symposium
pages: 321–336
link: https://www.usenix.org/conference/13th-usenix-security-symposium/understanding-data-lifetime-whole-system-simulation
original: https://www.usenix.org/legacy/publications/library/proceedings/sec04/tech/full_papers/chow/chow_html/index.html
edition: USENIX 2004 proceedings HTML; figures not visually inspected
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

# Understanding Data Lifetime via Whole System Simulation

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Original USENIX proceedings HTML, methods/results passages and publisher byline/BibTeX page read. Draft first Fact lacked an exact quote; add checked short quotation.

Read source: [original](https://www.usenix.org/legacy/publications/library/proceedings/sec04/tech/full_papers/chow/chow_html/index.html).

## Who is behind it

Stanford researchers evaluate their own simulator; NSF-supported.

## Facts

- Password tracing in Mozilla 1.5-r1 found residuals in browser strings, X events and "Kernel socket buffers" (§4.1.1; version in footnote3). Original 2004 whole-system-simulation experiment on selected paths. ^f1
- A string-comparison operation could create an unnecessary "heap copy" of sensitive string data (§4.2.3, Fig.1 discussion). Original code/example analysis, not a universal remanence estimate. As of 2004-08 source edition. ^f2

## Views

- Chow and colleagues present whole-system tracing as an error-finding aid, reasoning from copies missed within individual components; it cannot prove absence of errors. ^v1

## Summary

The paper follows sensitive values across software components rather than inspecting only an application's explicit buffers. The checked examples show both cross-component remnants and an unnecessary copy created by string handling. This makes the technique useful for discovering hidden state on exercised paths. Its tracking universe and propagation rules still bound what can be seen, and the authors do not target malicious software deliberately evading the tracker. The work therefore motivates tracing and inventory checks without certifying complete erasure or recovery impossibility for modern accelerators or model weights.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Main-memory and selected-register tracking on exercised paths; device, SIMD and some control state excluded. Nonmalicious software assumed; no GPU/model-weight experiment or absence proof.
