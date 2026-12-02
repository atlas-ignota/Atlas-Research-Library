---
type: source
kind: paper
title: "Agent Flight Recorder: Tamper-Evident Audit Trails with On-Chain Anchoring for Long-Horizon Tool-Using Agents"
author: ["Bindschaedler, Laurent","Botha, Quentin","Siebenbrunner, Christoph"]
issued: 2026-09-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.01931"
arxiv: "2609.01931"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Agent Flight Recorder: Tamper-Evident Audit Trails with On-Chain Anchoring for Long-Horizon Tool-Using Agents

**Provenance.** Agent reading subagent read §§III, VI and VIII; original preprint. `bib` (run 2026-10-12) returns the arXiv record; the earlier draft noted the arXiv record says the paper was accepted at BCCA 2026, not checked against a proceedings listing.

**Who is behind it.** Max Planck Institute for Software Systems and Vienna University of Economics and Business researchers; authors evaluate their own blockchain-anchored design.

## Facts

- "Within-epoch suppression is undetectable from the log alone." (§VIII-A). September 2026; original stated limitation. ^f1
- If separately stored payloads are lost, "content is unrecoverable" (§VIII-A), even when commitments survive. Same version; original limitation. ^f2
- Full synthetic configuration: median "47.6" μs, P99 30,020.9 μs, 512 bytes/event (Table II). September 2026; original local measurement, excluding network anchoring round-trip. ^f3
- Four tamper classes at ten positions in 10,000 synthetic events yielded "100%" Full detection (Table IV); real-trace validation covers 38 events (§VI-C). Same date; original bounded tests. ^f4

## Views

- Authors favor binding proposed actions, authorization, dispatch, effects and provenance in an anchored trail; bypassed actions and false post-compromise entries remain weaknesses (§VIII). ^v1

## Summary

Integrity commitments and recoverable content are separate assets. Synthetic tamper detection tests assess selected modifications to recorded events, not completeness or truth of all agent actions.

## Key numbers

- Performance: ^f3. Synthetic tamper detection and real-trace sample size: ^f4.

## Methods and limits

Small real trace, synthetic tampering; no non-blockchain integrity comparator or forensic containment experiment.
