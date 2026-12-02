---
type: "source"
kind: "paper"
title: "GAROTA: Generalized Active Root-Of-Trust Architecture"
author: ["Aliaj, Esmerald","Nunes, Ivan De Oliveira","Tsudik, Gene"]
issued: "2021-02-13"
publisher: "arXiv"
arxiv: "2102.07014"
link: "http://arxiv.org/abs/2102.07014"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/sec22-aliaj.pdf"
---

# GAROTA: Generalized Active Root-Of-Trust Architecture

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://www.usenix.org/system/files/sec22-aliaj.pdf); USENIX Security 2022 published paper; targeted §§3–5 plus conclusion/acknowledgments. Selected reading; no independent reproduction. Published read title adds (for Tiny Embedded Devices); helper metadata describes the 2021 arXiv version. The 2022 USENIX paper and preprint are versions of one work.

## Who is behind it

UC Irvine/RIT authors evaluate their architecture. Funding: SRC, NSF and a Peraton Labs subcontract.

## Facts

- The re-trigger specification deliberately uses Weak Until to permit trusted code that executes indefinitely. "the TCB code may execute indefinitely" (§4.3, printed p.2249 (PDF p.8), lines 544–547). original formal specification explanation, as of 2022; read edition as of 2022. ^f1
- The NetTCB example omits authentication of received critical commands for simplicity, while stating that deployed critical commands should be authenticated inside the TCB. "we omit" (§5.3, printed p.2254 (PDF p.13), lines 976–980). original example limitation, as of 2022; read edition as of 2022. ^f2

## Views

- Aliaj et al. advocate general active roots of trust while leaving trusted application-code correctness to developers. ^v1

## Summary

GAROTA binds hardware events to protected trusted-code execution and retriggering. Its logical goals do not prove application-specific code correctness, termination or physical effects. An example that omits command authentication illustrates the gap between invocation guarantees and a complete deployed response mechanism.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Conditional MCU model; no application proof audit, deployment reproduction or table verification.
