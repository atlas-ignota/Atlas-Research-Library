---
type: source
kind: paper
title: "Sandlock: Confining AI Agent Code with Unprivileged Linux Primitives"
author: ["Wang, Cong","Zheng, Yusheng"]
issued: 2026-05-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.26298"
arxiv: "2605.26298"
license: "CC BY 4.0"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Sandlock: Confining AI Agent Code with Unprivileged Linux Primitives

**Provenance.** v1 HTML read across design, evaluation and boundaries; original open implementation proposal. `bib` (2026-10-12) returns the arXiv record only; the note earlier gave the venue as the Agentic OS Workshop at ASPLOS 2026, which `bib` does not confirm.

**Who is behind it.** Multikernel Technologies and UC Santa Cruz authors assessing their own software.

## Facts

- "All ten checks behaved as the policy requires." (§6). Original May 2026 deterministic scope/network/resource tests. ^f1
- Hostnames are resolved and "pinned for the child process"; wildcard hostnames are excluded (§4.5). Original May 2026 design. ^f2

## Views

- Authors trust the kernel/supervisor and place "side channels" outside their threat model (§2.1). ^v1

## Summary

Landlock/seccomp enforce static rules; a supervisor mediates runtime destinations and optional HTTP authority. Differently confined stages separate private-data and network capabilities. This supplies executable enforcement but no comprehensive adversarial validation. Pipes remain explicit information channels: capability separation does not prove that their contents are safe.

## Key numbers

- Ten checks (Table 3); roughly 5 ms startup overhead; on-behalf echo adds roughly 35 μs/round-trip (§6); see f1.

## Methods and limits

One workstation; deterministic tests and benchmarks, no reported adaptive escape sweep. HTTPS method/path enforcement requires a trusted sandbox CA; otherwise endpoint policy applies (§4.6). Network effects cannot be rolled back (§8).
