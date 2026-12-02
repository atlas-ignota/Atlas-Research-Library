---
type: source
kind: paper
title: "ICSLure: A Very High Interaction Honeynet for PLC-based Industrial Control Systems"
author: ["Pironti, Francesco Aurelio","Furfaro, Angelo","Blefari, Francesco","Felicetti, Carmelo","Lupinacci, Matteo","Romeo, Francesco"]
issued: 2025-09-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.04080"
doi: "10.48550/arXiv.2509.04080"
arxiv: "2509.04080"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ICSLure: A Very High Interaction Honeynet for PLC-based Industrial Control Systems

**Provenance.** Read v1 architecture, wind-turbine implementation and evaluation (§§4–6). Preliminary-work citation appears on its title page; no separate note created. Bibliography verified with `bib` on 2026-10-12 (not retracted; only v1 exists). On 2026-10-12 the full-text pass checked f1–f3 and v1 against the 26-page v1 PDF; all quotes match, and printed page numbers were added (f1 p. 17; f2 p. 20; f3 and v1 p. 22). No full text is made: although arXiv lists its non-exclusive licence, the PDF carries the ACM template notice "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee" (p. 1), which the library rule treats as a no-redistribution notice, so the note is tier 2.

**Who is behind it.** University of Calabria and IMT Lucca researchers evaluate their own framework; academic prototype, not an independent recognition audit.

## Facts

- A physical "S7-1200" controls a Simulink turbine through analog/digital I/O (§5.2.2, p. 17). As of 2025-09-04; original implementation. ^f1
- Thirty internet-facing days collected over 2 GB, but "no sophisticated or targeted attacks were observed" (§6.1, p. 20). Same date; original field observation. ^f2
- HoneyJudge has "no official public release" (§6.3, p. 22); comparison draws parallels with its documented idling-PLC result. Same date; authors' account, referencing [[HoneyJudge - A PLC Honeypot Identification Framework Based on Device Memory Testing]]. ^f3

## Views

- Authors call their setup "virtually indistinguishable from an operational industrial system" (§6.3, p. 22), reasoning from real hardware and dynamic I/O; no blinded success rate accompanies the claim. ^v1

## Summary

The turbine has real PLC execution, simulated mechanics and networked engineering access. Local service attacks and malware exercises demonstrate logging; scanners recognize ICS services.

**Library assessment:** distinguish those controlled attacks from the public exposure, which did not observe sophisticated targeting. Real PLCs remove many software-emulation fingerprints, while process simulation still needs validation. The HoneyJudge passage first says the framework was used, then explains that its unavailable tool permits comparison by documented procedures. It should be recorded as an analogy rather than an independently reproduced benchmark. Strong concealment language does not resolve that gap.

## Key numbers

- 30 days; over 2 GB (§6.1, p. 20; Fact f2).
- One physical S7-1200 implementation (§5.2.2, p. 17; Fact f1).

## Methods and limits

Creator-run attacks, public telemetry and qualitative comparison. Simplified controller and demand model (§5.2); no reported blinded adversaries, process-equivalence test or AI-traffic attribution.
