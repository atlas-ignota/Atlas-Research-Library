---
type: source
kind: webpage
title: "Session event stream"
author: ["Anthropic"]
publisher: "Claude Platform Docs"
link: "https://platform.claude.com/docs/en/managed-agents/events-and-streaming"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Session event stream

**Provenance.** Read Interrupt the agent, tool-result handling and status definitions directly. No publication date is shown. Current beta documentation, accessed October 12, 2026.

**Who is behind it.** Anthropic documents its hosted product. Specified semantics, without independent implementation tests or performance measurements.

## Facts

- The event submission returns "as soon as the events are queued". Until application, the interrupt's processed_at is null and the session remains running (Interrupt the agent). As of access date; original API documentation. ^f1
- Model generation stops on interruption, but it "can take longer to apply while tool calls are running" (same section). Same date; documented latency qualification without a bound. ^f2
- An open workflow can keep the session running and prevent an idle event; interrupting the turn does not end those runs (same section; anchor "ends none of them"). Same date; original documentation. ^f3

## Views

No independent effectiveness finding.
