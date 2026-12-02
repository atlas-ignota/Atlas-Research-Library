---
type: source
kind: paper
title: "CompCert: Practical Experience on Integrating and Qualifying a Formally Verified Optimizing Compiler"
author: ["Kästner, Daniel","Barrho, Jörg","Wünsche, Ulrich","Schlickling, Marc","Schommer, Bernhard","Schmidt, Michael","Ferdinand, Christian","Leroy, Xavier","Blazy, Sandrine"]
issued: 2018
publisher: "Embedded Real Time Software and Systems (ERTS 2018)"
link: "https://hal.science/hal-01643290"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control", "Cyber and infrastructure resilience"]
topics: ["Formal verification effort and specification intent","Formal verification of industrial and embedded control software","Failures at formal verification boundaries","Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CompCert: Practical Experience on Integrating and Qualifying a Formally Verified Optimizing Compiler

**Provenance.** Read [author PDF](https://xavierleroy.org/publi/erts2018_compcert.pdf), §§4–6. November 2017 HAL preprint and January 2018 conference edition are one work. The full text reproduces the HAL deposit (v1, submitted 21 November 2017, taken from a Wayback Machine copy because hal.science blocked automated fetching); apart from HAL's cover sheet, its text is identical to the author PDF, and its pages 1–9 match the PDF page numbers cited here. On 2026-10-12 the full-text pass checked f1, f2 and v1 against it; quotes and page locations match. Full text: CompCert - Practical Experience on Integrating and Qualifying a Formally Verified Optimizing Compiler - Full text.

**Who is behind it.** CompCert/AbsInt developers, academics and MTU deployment engineers; direct implementation experience with commercial interests.

## Facts

- The cumulative CompCert proof is described as 100,000 Coq lines and "6 person-years of effort" (§4.2, PDF p.5). Original authors' report, 2018; not the MTU integration budget. ^f1
- The restricted C application needed "one related change to the source code" (§5, PDF p.6). Interrupt entry/exit still required separate handwritten assembly plus build/linker adjustments. Original integration experience, 2018. ^f2
- The application is an MTU controller for an "emergency power generator" (§7, PDF p.8), in the nuclear-power domain (§2, p.2). Original integration/qualification account, 2018; no named plant, installed revision or commissioning date reported. ^f3
- The proof excludes "preprocessing, assembling and linking" and parts of parsing; MTU supplements it with validation and translation checks (§6, PDF pp.7–8). Original qualification scope, 2018. ^f4

## Views

- Authors recommend supplementing compiler correctness with runtime-error analysis, preprocessing tests and assembly/binary validation for qualification (§§4,6); project-specific assurance rationale. ^v1

## Summary

Successful adoption depended on an already restricted source-language subset and additional tooling outside the compiler proof. Few application edits therefore do not establish a small total integration cost. Qualification also covers supporting tools and the final executable chain. Total effort remains unmeasured.

## Key numbers

Compiler development estimate above; no person-hours reported for integration, qualification or maintenance.

## Methods and limits

Single emergency-generator controller integration/qualification case; existing coding discipline favors portability. Developer/vendor report, not a comparative AI study. The 2026-10-12 industrial-control pass reread §§2,6–7 and narrowed the earlier deployment wording: the paper does not identify an installed nuclear-unit revision or installation date.

## 2026-10-15 — codex-1 — gpt-6 (Codex) — final executable checks

**Provenance.** Re-read the paper's full-text conversion, §§4.4,5–6, already held with this source. The following is the authors' 2018 integration report, not a claim about all current Valex targets.

### Facts
- Valex compares CompCert's internal abstract assembly with disassembled functions in the fully linked executable, checking symbols, variable sizes, initialization and sections (§4.4: "disassembled machine instructions match the abstract assembly code"). Original design account, 2018. ^f-c1-20261015-1
- The described implementation supports PowerPC with Diab or GCC4.8/binutils2.24 (§4.4: "linked PowerPC executables"). Original scope statement, 2018. ^f-c1-20261015-2
- The application account reports using Valex, integrating generated code on target hardware and synthetic-environment testing (§5, Code Performance: "subjected to the Valex tool"). Original vendor/deployer report, 2018; not independent replay or an end-to-end machine-checked deployment theorem. ^f-c1-20261015-3

### Why this matters
The proof's assembly-output boundary is supplemented by a concrete final-binary comparison and platform testing; those additional tools and their configuration still need assurance.
