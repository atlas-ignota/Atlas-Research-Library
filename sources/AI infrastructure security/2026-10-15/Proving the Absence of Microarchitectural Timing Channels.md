---
type: "source"
kind: "paper"
title: "Proving the Absence of Microarchitectural Timing Channels"
author: ["Buckley, Scott","Sison, Robert","Wistoff, Nils","Millar, Curtis","Murray, Toby","Klein, Gerwin","Heiser, Gernot"]
issued: "2023-10-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2310.17046"
doi: "10.48550/arXiv.2310.17046"
arxiv: "2310.17046"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Proving the Absence of Microarchitectural Timing Channels

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Lead4434; original v1 HTML §§1–10 read; latest listed edition.

**Who is behind it.** UNSW Sydney; University of Melbourne; ETH Zürich; Proofcraft. UNSW/Melbourne/ETH/Proofcraft verification researchers; firsthand designers assessing their own approach.

## Facts

- Theorem4.2 conditions confidentiality preservation on secure base,partition-subset invariant and correct switching;hardware flush/partition/deterministic-time primitives are required. Source text: "correctly implemented domain switch sequence" (§4.5,Theorem4.2;§5,Hardware Requirements). source edition 2023-10-25; original documented statement; checked 2026-10-15. ^c2i-20261015-178-f1
- At writing,refinement-proof repair is incomplete;the claimed extension theorem does not certify all final C implementation/refinement obligations. Source text: "not made significant progress" (§6.3,proof-repair discussion). source edition 2023-10-25; original documented statement; checked 2026-10-15. ^c2i-20261015-178-f2

## Views

Buckley and colleagues argue touched-address overapproximation makes timing isolation tractable (§10). Strong conditional proof contribution; incomplete deployment assurance. ^c2i-20261015-178-v1

## Summary

Isabelle/HOL extension theorem plus revised kernel implementation and narrow empirical check, not end-to-end verified seL4 timing security.

## Key numbers

- Theorem4.2 conditions confidentiality preservation on secure base,partition-subset invariant and correct switching;hardware flush/partition/deterministic-time primitives are required. (§4.5,Theorem4.2;§5,Hardware Requirements).

## Methods and limits

Single core, no hardware multithreading; separation-only policy. Shared-interconnect and off-chip state excluded (§§1–2.3); permitted cross-domain communication remains future work (§8.3). Measurement is not a GPU/cloud guarantee.

Read conditional theorem,hardware requirements and unfinished proof-repair passages;no proof-assistant artifact replication.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Both quotations hold;retain at-time-of-writing qualification and conditional proof boundary.

## Versions and access

- https://arxiv.org/abs/2310.17046v1
- https://arxiv.org/html/2310.17046v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/Proving the Absence of Microarchitectural Timing Channels.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Theorem4.2 requires a secure base, touched-address partition invariant and "correctly implemented domain switch sequence" (§4.5); hardware partitioning, flushes and bounded timing remain assumptions (§5). As of 2023-10-25; original source statement. ^c2imp20261015-86-f1

- Refinement repair: "not made significant progress" (§6.3). C-preservation propositions are prospective (§6.5), not completed implementation proofs. As of 2023-10-25; original source statement. ^c2imp20261015-86-f2

### Source check

Primary passage checks completed for the two Facts below.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

### Versions and access

- https://arxiv.org/abs/2310.17046v1
- https://arxiv.org/html/2310.17046v1
