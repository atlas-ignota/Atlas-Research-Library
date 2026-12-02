---
type: source
kind: paper
title: "Termination detection for diffusing computations"
author: ["Dijkstra, Edsger W.", "Scholten, C.S."]
issued: 1980-08
publisher: "Information Processing Letters"
link: "http://dx.doi.org/10.1016/0020-0190(80)90021-6"
doi: "10.1016/0020-0190(80)90021-6"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Termination detection for diffusing computations

**Provenance.** Followed the quiescence paper's backward citation. Read the [author-archive EWD684 transcription](https://www.cs.utexas.edu/~EWD/transcriptions/EWD06xx/EWD684.html); journal metadata from [Eindhoven's institutional record](https://research.tue.nl/en/publications/termination-detection-for-diffusing-computations/). Also located the [published-work manuscript EWD687a](https://www.cs.utexas.edu/~EWD/ewd06xx/EWD687a.PDF); its scanned body was not read. These are versions of one work, with the evidence below specifically from EWD684. The publisher notice on the manuscript permits copies for "the reader’s personal research and study"; no redistributed full text made. `bib` (run 2026-10-12) gives Information Processing Letters, August 1980 (the earlier draft's volume and pages, 11(1), 1–4, are not in its output) and found no retraction.

**Who is behind it.** Dijkstra lists Burroughs; Scholten lists Philips Research Laboratories. Foundational algorithm/proof, without an AI deployment experiment.

## Facts

- Completion signalling balances messages with "signals in the opposite direction" (EWD684, signalling-scheme paragraph). As of this manuscript; original protocol definition. ^f1
- The manuscript proves that a root completion signal implies the computation "has died out" (Theorem 1), and eventual signalling after termination (Theorem 2). As of this manuscript; original conditional proofs. ^f2

## Views

- Dijkstra and Scholten leave possible deadlock-detection adaptation unexplored (closing Remark); no empirical confidence supplied. ^v1

## Summary

The algorithm overlays acknowledgements and an engagement tree on a finite directed computation graph. Its invariants distinguish dispatched work from outstanding signalling obligations. The root can announce completion after descendant obligations have returned. The argument assumes bounded message-generating reactions and participants following the protocol.

**Library interpretation and original example.** Suppose an initiating agent sends a request to worker B and then exits. B's work remains an obligation even while the initiator has no runnable task. A receiver's terminal acknowledgement should therefore account for the work it accepted, rather than simply confirm that a cancellation message arrived.

A malicious agent deployment needs more than honest acknowledgement accounting. If an agent creates a job through an unrecorded service, a perfect tree over the recorded tasks still answers the wrong question. Likewise, a schedule that can inject tomorrow's work prevents today's apparent inactivity from establishing a durable stop. Use the paper to specify the evidence target, then test the deployment's coverage separately.

## Key numbers

- No measured shutdown latency, fleet size or detection recall; formal finite-graph setting (opening definition).

## Methods and limits

Proof over cooperative instrumented participants. EWD684 is an author manuscript; no claim that every formulation matches EWD687a. Bibliography/retraction check pending.
