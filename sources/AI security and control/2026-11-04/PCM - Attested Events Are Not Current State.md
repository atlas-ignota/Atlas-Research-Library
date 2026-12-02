---
type: "source"
kind: "paper"
title: "PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication"
author: ["Ghosh, Bravish"]
issued: "2026-10-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.39109"
doi: "10.48550/arXiv.2610.39109"
arxiv: "2610.39109"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication

**Provenance.** Imported from dot escher 2026-11-04/PCM - Attested Events Are Not Current State.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.39109v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "never that nothing happened since" (13.1). Existential historical claims cannot establish no later change; all10 false accepts were stale-evidence cases. Later draft mechanisms proposed. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Replay state is per process" (11 Known gaps of reference implementation). Replicas sharing receiver identity need sender routing; A2A gateway forwards without PCM verification. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Reliable receiving-side enforcement, current-state checks and trust in signers remain distinct from authentic message evidence. ^v1

## Summary

PCM attaches signed log evidence to claims exchanged among agents. The evidence comes from an attesting signer and trusted executors rather than the sending agent's own account. Its central limitation is temporal: evidence that a test or write succeeded proves a historical event, not that the current state still satisfies the claim. The paper attributes its ten false accepts to stale evidence and proposes later mechanisms for showing intervening events or binding claims to exact artifacts. It also records reference-implementation gaps, including per-process replay state and forwarding without verification. Reliable receiving-side enforcement, current-state checks and trust in signers remain distinct from authentic message evidence.

## Methods and limits

Trusted signer/executors explicit assumptions; no repository inspection or production containment test.
