---
type: source
kind: webpage
title: "Tracing"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/agents-api/tracing"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction","Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Tracing

**Provenance.** Read the complete substantive tracing/export sections on 2026-10-12; found through current Agents API navigation.

**Who is behind it.** Hosted runtime vendor; documented behavior has not been independently exercised.

## Facts

- New sessions have tracing "enabled by default" (opening). Recorded spans can expose model inputs/outputs, tool arguments/results, delegation, status and timing. As of access; original. ^f1
- Export needs organization enablement and project read permission: "Trace export must be enabled for your organization" (Export session traces). Same date; original. ^f2
- Traces are built after turn completion; export covers currently available traces and "does not set up automatic delivery of future traces" (When traces are ready; Export session traces). Same date; original. ^f3

## Views

- OpenAI presents trace inspection as a way to understand agent activity; no forensic completeness claim. ^v1

## Summary

The Agents API exposes a structured trace tree that can help reconstruct a turn. Its export endpoint returns paginated OTLP JSON. The Facts identify three distinct conditions: default collection, permission to extract records, and records actually ready at extraction. The documentation repeatedly qualifies fields as recorded or available; this reading found no retention duration on this page.

**Library inference.** Investigators should avoid treating a completed answer, an idle session or a downloaded page as proof that all evidence has arrived. They need to establish the boundaries of a turn, the completeness of the exported tree and whether late data changes the account. A partial export could still be useful if its coverage is stated.

Trace custody is also an access problem. An incident-review agreement should make the relevant project permission and organization export setting concrete before the incident. A dashboard visible to the original operator does not automatically confer access to a separate reviewer.

For independent validation, record a benign workflow's actual tool dispatch and compare it with the exported agent, generation and tool spans. Include concurrent delegation, errors and interrupted turns. Then check whether the same artifacts can still be retrieved after the intended review delay. These are proposed tests, not experiments performed here.

The operational goal is a durable, attributable history that survives routine cleanup and can be joined to external effects; a trace format alone cannot establish that goal.

## Key numbers

- No trace-retention duration established on the page.

## Methods and limits

Documentation review only; pagination, permissions and delayed readiness are explicit limits.
