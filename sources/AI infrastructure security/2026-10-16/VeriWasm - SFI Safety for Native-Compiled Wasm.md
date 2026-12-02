---
type: "source"
kind: "paper"
title: "Доверя́й, но проверя́й: SFI safety for native-compiled Wasm"
author: ["Johnson, Evan","Thien, David","Alhessi, Yousef","Narayan, Shravan","Brown, Fraser","Lerner, Sorin","McMullen, Tyler","Savage, Stefan","Stefan, Deian"]
issued: 2021
publisher: "Proceedings 2021 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2021.24078"
doi: "10.14722/ndss.2021.24078"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Доверя́й, но проверя́й: SFI safety for native-compiled Wasm

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://www.ndss-symposium.org/wp-content/uploads/ndss2021_5B-3_24078_paper.pdf). Other versions/routes of this work: [publisher / author copy](https://www.ndss-symposium.org/wp-content/uploads/ndss2021_5B-3_24078_paper.pdf); [DOI / publisher](https://doi.org/10.14722/ndss.2021.24078).

## Who is behind it

UCSD, Stanford, Fastly Labs byline. Acknowledgments: gifts from Fastly and Cisco; NSF CCF-1918573; CONIX JUMP center sponsored by DARPA.

## Facts

- Coq proof excludes disassembly, control-flow graph creation and x86-64 to w64 translation. Exact wording: "only verify the analysis passes" (§V, PDF p.8). As of 2021; original source. ^f1
- Test suite reconstructs previous SFI/compiler bugs via original proof-of-concept code or handwritten/translated assembly; it is not eleven newly discovered bugs. Exact wording: "suite of 11 bugs" (§VI-A, PDF p.10). As of 2021; original source. ^f2
- Authors validate 119 binaries from four benchmark sets, including 103 Fastly modules and Firefox libraries; the claim applies to this evaluated set. Exact wording: "no false positives" (§VI-B, PDF p.11). As of 2021; original source. ^f3

## Views

- Johnson et al.: They advocate verifying safety properties of native compiled binaries as a simpler practical alternative to proving an entire industrial optimizing compiler. (§I; §IX). Confidence not quantified. ^v1

## Summary

VeriWasm checks software-fault-isolation properties of native x86-64 binaries produced from WebAssembly. Its soundness proof covers modeled analysis passes while leaving disassembly, control-flow reconstruction and machine-code translation outside that proof. The evaluation reconstructs earlier SFI bugs and checks benign binaries, including Fastly modules. The authors describe deployment at Fastly. The current verifier targets Lucet and leaves the runtime outside its verification scope.

## Key numbers

11 reconstructed bugs (^f2); 119 validated binaries, including 103 Fastly modules (§VI-B; ^f3).

## Methods and limits

Offline x86-64 Lucet analysis using abstract interpretation and Coq w64 model. §VII says disassembler unverified, current verifier targets Lucet only, and Wasm runtime is unverified/out of scope. Author self-evaluation; no artifact execution.
