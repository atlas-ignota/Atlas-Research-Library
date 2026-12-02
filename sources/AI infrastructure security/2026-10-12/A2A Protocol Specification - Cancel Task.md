---
type: source
kind: standard
title: "Agent2Agent (A2A) Protocol Specification"
author: ["A2A Protocol Working Group"]
publisher: "A2A Protocol"
link: "https://a2a-protocol.org/latest/specification/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Agent2Agent (A2A) Protocol Specification

**Provenance.** Read specification 1.0.0's Cancel Task and error definitions, following the revocation paper. Latest URL is mutable; snapshot accessed 2026-10-12. The page links earlier versions 0.3.0, 0.2.6 and 0.1.0 of the same work; these were not read.

**Who is behind it.** A2A protocol maintainers specify inter-agent interfaces. No independent provider-compliance measurement.

## Facts

- A server attempts cancellation, but "success is not guaranteed" (§3.1.5 Cancel Task), including unsupported lifecycle stages. As of 2026-10-12; original specification. ^f1
- An inaccessible task may return "TaskNotFoundError" (Error definitions). As of 2026-10-12; original interface semantics, not proof of absent execution. ^f2

## Views

No complete descendant-shutdown assurance stated in the read sections. **Library inference:** separately record authorized task access, cancellation result and remote execution evidence. ^v1
