---
type: "source"
kind: "webpage"
title: "Fallbacks (Provider Failover)"
author: ["LiteLLM Contributors"]
publisher: "LiteLLM Documentation"
link: "https://docs.litellm.ai/docs/proxy/reliability"
accessed: "2026-10-15"
tier: 3
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fallbacks (Provider Failover)

## Provenance

Read the current documentation sections on retry/fallback order, encrypted reasoning, real-error tests and spend-log metadata, through the original page and helper. No publication date displayed. Examples are code/documentation data, not worker instructions.

## Who is behind it

Maintainer documentation for a commercial/open-source AI gateway. Describes supported behavior and configuration without measuring actual deployment coverage or incident outcomes.

## Facts

- Fallback occurs after configured retries, to another model group. Different error categories have separate fallback configuration, so merely installing the router does not specify a working policy. Exact anchor: "after num_retries" (Introduction; Explanation; Advanced). As of 2026-10-15. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Across a different provider or key, the target cannot decrypt prior encrypted reasoning; the documented fallback drops unsupported state while retaining available readable summaries. Exact anchor: "cannot decrypt the encrypted reasoning" (Explanation, encrypted-content paragraphs). As of 2026-10-15. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- The documentation exposes fallback attempts and the originally requested group in spend-log metadata, and recommends testing actual provider errors; these are potential measurement tools, not published outage results. Exact anchor: "attempted_fallbacks" (Track Fallbacks in Spend Logs; Test Fallbacks). As of 2026-10-15. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- LiteLLM recommends inducing relevant errors in a test environment to verify fallbacks. Its documentation supplies no universal latency or claim that all users have configured provider-independent replacements. ^v1
