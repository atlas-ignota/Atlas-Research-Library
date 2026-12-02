---
type: "source"
kind: "paper"
title: "CertiKOS: An Extensible Architecture for Building Certified Concurrent OS Kernels"
author: ["Gu, Ronghui","Shao, Zhong","Chen, Hao","Wu, Xiongnan (Newman)","Kim, Jieung","Sjöberg, Vilhelm","Costanzo, David"]
issued: 2016-11
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gu"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Formal verification of cloud isolation and control components"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# CertiKOS: An Extensible Architecture for Building Certified Concurrent OS Kernels

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Abstract/introduction, proof scope and assumptions, evaluation bug/scaling passages, conclusion, acknowledgments.

[Read edition](https://flint.cs.yale.edu/certikos/publications/certikos.pdf). Other versions/routes of this work: [publisher / author copy](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gu); [publisher / author copy](https://flint.cs.yale.edu/certikos/publications/certikos.pdf).

## Who is behind it

Yale University, confirmed by publisher page and manuscript. NSF 1065451, 1521523, 1319671; DARPA FA8750-12-20293, FA8750-16-2-0274, FA8750-15-C-0082; Hao Chen partly supported by China Scholarship Council. Authors develop and assess their own system.

## Facts

- The certified concurrent kernel was implemented in 6,500 lines of C/x86 assembly; authors report Coq verification of contextual functional correctness. Exact wording: "6500 lines of C and x86 assembly" (Abstract and introduction; printed pp.653–654). As of 2016; original implementation/proof claim. ^f1
- Verification exposed a ticket-lock overflow bug despite earlier tests; replacing a less-than comparison with inequality repaired it. Exact wording: "passed all our tests" (§5, printed p.664). As of 2016; original development report. ^f2
- The authors report 2.62–2.71× three-core versus one-core throughput in a server/client benchmark whose pairs are on different CPUs without cross-core communication. Exact wording: "no cross core communication" (§5, printed p.665). As of 2016; original benchmark; prose values, not a graph reading. ^f3

## Views

- Gu et al.: Layered specifications and contextual refinement make fine-grained concurrent kernel verification feasible and practical. Reason: Their approach decomposes interdependent concurrent kernel objects into separately verified layers. (Conclusion; abstract/introduction). Confidence not quantified. ^v1

## Summary

CertiKOS presents a layered method for proving a concurrent operating-system kernel correct against its specifications. Separate abstraction layers support contextual refinement while threads interleave and share fine-grained synchronization. The authors implement mC2, prove its functional correctness in Coq and describe a ticket-lock defect exposed during verification after testing had missed it. Their performance study includes a deliberately communication-free multicore workload. The paper identifies substantial trusted and unmodeled components alongside its verified kernel.

## Key numbers

6,500 C/assembly lines (^f1); three-core throughput 2.62–2.71 times the one-core baseline in the specified benchmark (^f3).

## Methods and limits

Formal contextual refinement in Coq plus four-core benchmarks. Authors assume sequentially consistent atomics; additional work needed for x86 TSO. TLB unmodeled. Assembler, bootloader, PreInit and ELF loader unverified.
