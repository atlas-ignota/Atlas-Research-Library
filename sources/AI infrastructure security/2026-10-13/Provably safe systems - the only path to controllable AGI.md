---
type: source
kind: paper
title: "Provably safe systems: the only path to controllable AGI"
author: ["Tegmark, Max", "Omohundro, Steve"]
issued: 2023-09-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2309.01933"
arxiv: "2309.01933"
accessed: 2026-10-13
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Guaranteed-safe AI proposals"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Provably safe systems: the only path to controllable AGI

**Provenance.** Found through citations in [[Towards Guaranteed Safe AI]] and its critiques. Read [arXiv v1](https://arxiv.org/html/2309.01933), §§1–9, especially infrastructure, synthesis and hardware challenges. Bibliography verified with the supplied helper. 

**Who is behind it.** Tegmark is affiliated with MIT physics and the Institute for AI & Fundamental Interactions; Omohundro with Beneficial AI Research. This is an explicitly ambitious safety manifesto, making strong necessity claims. The paper is not an empirical demonstration of its proposed technological base; funding was not checked.

## Facts

- The proposed protected substrate combines "Proof-carrying code" and "Provably Compliant Hardware" (§2). Original definitions, September 2023. ^f1
- The agenda explicitly includes "Securing critical infrastructure" (§4) and suppliers of sufficiently powerful hardware refusing uncertified code. Original proposals, September 2023; not installed requirements. ^f2
- The authors acknowledge components "don’t yet exist" (§8). Original development-status qualification, September 2023. ^f3
- Producing certified code requires "four basic challenges" (§4): algorithm discovery, specification, implementation and proof. Original project decomposition, September 2023, not completed milestones. ^f4

## Views

- Tegmark and Omohundro envision global hardware/software standards that make violating approved contracts physically unavailable, including to malicious users (§§2,4,7). They argue that verified infrastructure can withstand arbitrarily intelligent adversaries within its assumptions; this is a worldview claim, not a demonstrated general theorem. ^v1
- They identify unavailable automated synthesis, correct human specifications, physical approximation bounds, sensor reliability, tamper protection and governance capture as obstacles (§§5–9). Introspective conversion may require AGI before protection exists (§6); destructive tamper responses can create denial-of-service risks (§9.9). ^v2

## Summary

This paper proposes a more comprehensive endpoint than monitored use of an untrusted neural model. AI may discover algorithms and proofs, while only certified code executes on hardware that enforces human-approved contracts. Contracts constrain physical devices as well as software, and metacontracts govern changes to those constraints. The envisaged standard extends through powerful processors, chip factories and supply chains, allowing controls on further frontier development.

The authors prioritize existentially dangerous facilities, then the AI production substrate and wider infrastructure. The aim is to close paths through which untrusted cognition becomes harmful action, including attacks by humans using open models. They also propose narrower intermediate capabilities such as expiration, geofencing, throttling, kill switches and least privilege.

Their own challenge list makes the conditionality important. Hardware models must bound their approximation errors and cover an adversary's capabilities. Sensors must reliably report the state on which contract decisions depend. Manufacturing and provenance must protect the checker and its substrate. Human-selected terms must represent acceptable outcomes, and institutional rules must prevent capture by an actor controlling powerful AI.

The approach also depends on AI rapidly generating verified replacements at scale. The paper acknowledges that sufficiently capable automated code-verifying AI is not yet available, while describing existing small proof checkers and that extracting learned knowledge might require AGI-level capabilities. Its necessity argument is considerably stronger than the evidence of readiness offered by its examples.

## Key numbers

- Four synthesis obligations: algorithm discovery, specification, implementation and compliance proof (§4; ^f4). These are project requirements, not four completed stages.

## Methods and limits

Conceptual manifesto with references and challenge problems. Does not quantify cost, rollout coverage, acceptable residual physical risk or a deadline for replacing infrastructure. A mathematical proof constrains the specified model; deployment fidelity remains an obligation.
