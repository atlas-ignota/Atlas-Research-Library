---
type: "source"
kind: "paper"
title: "Towards Practically-Secure Tools for AI Agents"
author: ["Adam, Justus","Lu, Yuchen","Raghavan, Deepti","Schwarzkopf, Malte","Vasilakis, Nikos"]
issued: 2026-04-27
publisher: "Proceedings of the Sixth European Workshop on Machine Learning and Systems"
link: "http://dx.doi.org/10.1145/3805621.3807645"
doi: "10.1145/3805621.3807645"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Towards Practically-Secure Tools for AI Agents

## Provenance

Imported from dot escher 2026-10-16/Towards Practically-Secure Tools for AI Agents.md; draft reader: OpenAI assistant (model identifier unavailable). Read author-hosted paper's threat model, architecture and §§5–7; sampled §3.3 interposition and §5.1 oracle assumptions. Artifact and experiments not reproduced. [Read-edition source](https://atlas.cs.brown.edu/pdf/haven:euromlsys:2026.pdf). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Brown systems researchers evaluate their own prototype. The author-hosted paper states CC BY 4.0 and acknowledges public and industry support; it is preliminary systems evidence.

## Facts

- Client "interposes on every tool call" (§3.3, PDF p. 5); original, 2026. As of 2026-10-16; original source. ^f1
- Prototype "relies on a policy oracle" (§5.1, PDF p. 6); original, 2026. As of 2026-10-16; original source. ^f2
- Hybrid succeeds "across all three scenarios" (§5.2, PDF p. 7); original, 2026. As of 2026-10-16; original source. ^f3

## Views

- Adam et al. argue hybrid checking preserves usefulness (§7). Weight: credible mechanism, preliminary evidence, not whole-agent containment. ^v1

## Summary

The proposed enforcement combines static summaries of a tool's effects with fine-grained runtime sandboxes. A trusted client checks the supplied policy before each call, and tool-side analysis checks sandbox use. The hybrid can retain legitimate behavior while restricting specific effects more precisely than a single global sandbox. Its preliminary three-scenario evaluation is useful mechanism evidence, but one MCP server and replayed traces do not establish broad compatibility or whole-agent containment. Policy inference is delegated to an oracle in the prototype, and reliable remote attestation remains required for the full design.

## Key numbers

Three paired scenarios in §5.2; one tool-server prototype. Results are scenario comparisons, not an operational attack-prevention rate.

## Methods and limits

User, policy and client are trusted. Host/OS/binary manipulation is excluded; DNS-only network controls and unfinished provenance/transactions limit scope.
