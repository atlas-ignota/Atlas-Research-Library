---
type: source
kind: paper
title: "Collective Vector Clocks: Low-Overhead Transparent Checkpointing for MPI"
author: ["Xu, Yao", "Cooperman, Gene"]
issued: 2022-12-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2212.05701"
original: "https://arxiv.org/html/2212.05701v2"
doi: "10.48550/arXiv.2212.05701"
arxiv: "2212.05701"
edition: "arXiv v2, revised October 6, 2023; first submitted December 12, 2022"
accessed: 2026-10-15
license: "CC BY-SA 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2212.05701v2"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Collective Vector Clocks - Consistent Cuts Require Progress.md"
---

# Consistent cuts require progress

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Original v2 HTML read; registry establishes revision date. Bibliographic helper not run.

## Who is behind it

Northeastern researchers evaluate their own MANA algorithm on NERSC Perlmutter.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Authors' implementation and experiments, October 2023:

- MANA saves "only the memory regions associated with the upper half"; MPI/network-library memory is replaced on restart (§2.2). ^f1

- After a collective starts, checkpointing "must be deferred" until participating processes can finish (§4.1). Outstanding nonblocking operations are completed before capture (§4.3.2). ^f2

- VASP incurred "5.2% overhead", versus 10.6% with earlier barriers: 512 processes, four nodes, five repetitions (§5.2). ^f3

- An MPI_Ibcast case reached "up to 50%" overhead (§7); low-overhead headlines are workload-dependent. ^f4

## Views

Xu and Cooperman favor communicator clocks over extra barriers to reduce steady-state costs (§7). ^v1

## Summary and methods limits

CPU-MPI/Slingshot experiments measure runtime overhead, not worst-case request-to-safe-cut latency or adversarial freezing. Correct MPI programs must keep progressing to communication completion. Application restoration intentionally differs from preserving every network/library byte; neither GPU-state capture nor forensic completeness is demonstrated.
