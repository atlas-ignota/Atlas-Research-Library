---
type: source
kind: standard
title: "Agent Control Standard"
author: ["OWASP GenAI Security Project"]
publisher: "GitHub"
link: "https://github.com/GenAI-Security-Project/agent-control-standard"
accessed: 2026-10-13
tier: 3
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
license: "Apache-2.0 code and schemas; CC BY-SA 4.0 documentation"
status: unreviewed
standing: noncanonical
---

# Agent Control Standard

**Provenance.** Current default-branch README read, especially reference-implementation status and production-hardening sections. No dated publication assumed; this is a live repository describing ACS v0.1.0. Normative specification and implementation code were not audited or executed.

**Who is behind it.** OWASP community project; contributors advocate shared agent hooks and independent guardians. Tool compatibility is not evidence that Microsoft or Anthropic operates ACS.

## Facts

- The reference connects Microsoft's AGT to Claude Code/OpenCode; "Two of ACS's nineteen hook methods are evaluated live" (Where this reference implementation stands). As of 2026-10-13; original maintainer implementation claim. ^f1
- "The wire is not authenticated" and "The default failure posture is fail-open" (same section). Same date; original explicit hardening gaps. ^f2

## Views

- Maintainers call for production hardening, additional runtime ports and meaningful conformance evidence (Three more ways to help). No independent conformance verifier is provided for v0.1.0; no operating adopter was verified in this search. ^v1
