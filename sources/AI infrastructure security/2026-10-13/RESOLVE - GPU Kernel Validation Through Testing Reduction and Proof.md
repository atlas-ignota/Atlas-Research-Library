---
type: source
kind: paper
title: "RESOLVE: Language-Agnostic Validation of GPU Kernels Through Testing, Reduction, and Proof"
author: ["Gargary, Ashkan Vedadi","Martínez, Guido","Burckhardt, Sebastian","Ebner, Gabriel","Jangda, Abhinav","Musuvathi, Madan","Sorensen, Tyler"]
issued: 2026-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.05683"
arxiv: "2610.05683"
license: "CC BY 4.0"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RESOLVE: Language-Agnostic Validation of GPU Kernels Through Testing, Reduction, and Proof

**Provenance.** Very recent primary preprint, found forward from generated-GPU verification searches; read [v1](https://arxiv.org/html/2610.05683v1), §§3–6. Bibliography verified; no later edition inspected.

**Who is behind it.** UC Riverside, Math Inc. and Microsoft Research authors evaluating their own agent-assisted validation pipeline. No independent replay.

## Facts

- The authors state "A clean campaign is not a proof of race freedom" (§3.1, Limitations). Agents rewrite kernels into reduced forms; original-to-reduced correspondence is established through bitwise tests (§4). As of October 5, 2026; original methodological boundary. ^f1
- F*/Pulse proves equivalence of reduced programs "where numerical error is ignored" (§5). Eleven of fourteen selected KernelBench pairs complete the workflow (§6.2), with agent-generated representations and proofs. As of publication; original experiment. ^f2

## Views

- Authors recommend combining perturbation testing, reduction and proofs to catch and repair generated-kernel mistakes; the proof is one link in a mixed assurance chain. ^v1
