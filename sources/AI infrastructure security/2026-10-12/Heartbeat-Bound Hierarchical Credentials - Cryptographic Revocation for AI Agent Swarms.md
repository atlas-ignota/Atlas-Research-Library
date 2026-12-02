---
type: source
kind: paper
title: "Heartbeat-Bound Hierarchical Credentials: Cryptographic Revocation for AI Agent Swarms"
author: ["Deochake, Saurabh"]
issued: 2026-05-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.20704"
doi: "10.48550/arXiv.2605.20704"
arxiv: "2605.20704"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning","Autonomous replication and persistence of AI agents","Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Heartbeat-Bound Hierarchical Credentials: Cryptographic Revocation for AI Agent Swarms

**Provenance.** Primary v1 found while searching revocation timing. Reading agent read §§3–7; I checked latency tables and the real-LLM demonstration. Metadata from arXiv; bib verified on 2026-10-12. Agent-directed attack prompts omitted. On 2026-10-12 the full-text pass checked every quote and number in Facts, Views, Key numbers and Methods and limits against the full text and found no corrections needed. Full text: Heartbeat-Bound Hierarchical Credentials - Cryptographic Revocation for AI Agent Swarms - Full text.

**Who is behind it.** Deochake lists SentinelOne affiliation. Author-designed protocol and testbed; security-industry interest and no independent deployment replication established.

## Facts

- Five workers made 48 post-orchestrator-kill calls during an "11.9 s zombie window" before denial (§6.2, Real LLM Validation). As of May 2026; original experiment. ^f1
- A four-level hierarchy denied "all 48 non-root agents" within 16 seconds, against a stated 20-second bound (same section). As of same edition; original experiment. ^f2

## Views

- Deochake explicitly separates the termination window from "not the detection latency" (§7). Proposed use depends on enforcing endpoints, trusted clocks and protected parent keys, rather than discovering malicious behavior. ^v1

## Summary

The protocol binds delegated authorization to fresh parent-liveness evidence. GPT-4o-mini workers exercise guarded tools, and local protocol experiments test delayed communication and clock effects (§§3–6). The measured endpoint is authorization denial after the orchestrator stops.

**Library interpretation.** This is a counterexample to treating every descendant as immediately independent of the original control plane. Where every consequential action passes a trusted enforcing endpoint, delegation can retain a short response mechanism. It does not demonstrate that an independently serving open-weight model stops running, or that a workload cannot continue computing with resources already acquired.

For a rogue-deployment exercise, useful comparisons should preserve both endpoints: continuation of computation and continuation of protected actions. A worker can remain alive while being unable to access the original service; it can also retain a separate service whose verifier does not enforce the same credential system. The test therefore needs an inventory of surviving authorities and inference dependencies, rather than counting process termination alone.

A conditional engineering bound becomes a credible operational response only after detection, authorization and enforcement are connected. The study helps estimate the final link in a prepared environment. It leaves the earlier links and the global search for descendants open.

## Key numbers

- §6.2: protocol windows 7.8 seconds against an 8-second bound; 39.2 against 40 seconds.
- Real LLM Validation: OAuth comparator observed 175 calls over 44.7 seconds; its remaining hour-long lifetime is an extrapolation.
- Same section: 49 agents total, 48 descendants.

## Methods and limits

Local/simulated networks; no real multiregion campaign. Parent-key theft defeats the relevant offline guarantee (§3.2). One stress test reports 8.16 seconds against an 8-second bound (§6.2); do not describe every measurement as strictly within its bound.
