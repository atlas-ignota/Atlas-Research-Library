---
type: source
kind: standard
title: "Tasks"
author: ["Model Context Protocol Contributors"]
issued: 2026-07-28
publisher: "MCP Tasks Extension"
link: "https://tasks.extensions.modelcontextprotocol.io/specification/2026-07-28/tasks"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads", "Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Tasks

**Provenance.** Read the dated extension specification, especially creation, polling and cancellation, following the revocation paper.

**Who is behind it.** MCP protocol contributors define interface requirements. Normative design, not measured implementation behavior.

## Facts

- Tasks are "durable state machines" (introduction), representing asynchronous work and external jobs. As of 2026-07-28; original specification. ^f1
- "A server is not obligated to actually stop the work" (Task Cancellation); acknowledgement can precede observable termination. As of 2026-07-28; original normative semantics. ^f2
- "Eventual transition to `cancelled` is not guaranteed." (same section). As of 2026-07-28; original requirement boundary. ^f3

## Views

No empirical assurance or calibrated shutdown forecast is offered. **Library inference:** an acknowledgement cannot alone discharge a provider-work closure claim. ^v1

## Summary

The client advertises extension support; the server may return a durable task handle. Polling retrieves state/results, while cancellation expresses intent. The interface deliberately allows cooperative cancellation and eventual consistency.

## Key numbers

No termination-latency bound specified in the read cancellation section.

## Methods and limits

Specification reading; no server tested. A terminal status, descendant inventory and effect-sink evidence remain separate observations.
