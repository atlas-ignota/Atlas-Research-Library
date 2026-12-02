---
type: source
kind: webpage
title: "Integrations and observability"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/agents/integrations-observability"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction","Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Integrations and observability

**Provenance.** Official Agents SDK Tracing section read 2026-10-12, following the API documentation navigation.

**Who is behind it.** SDK developer describing its own instrumentation; no measured coverage test.

## Facts

- Tracing is "enabled by default in the normal server-side SDK path" (Tracing). As of access; original documentation. ^f1
- Structured records can include model/tool calls, outputs, handoffs, guardrails and custom spans: "Every run can emit a structured record" (same section). Same date; original, qualified capability rather than guaranteed complete capture. ^f2

## Views

- OpenAI recommends traces for debugging and feeding workflow evaluations (Tracing); confidence unstated. ^v1
