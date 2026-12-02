---
type: "source"
kind: "post"
title: "Claude Fable 5 Access Suspended"
author: ["LLM Gateway"]
issued: "2026-06-13"
publisher: "LLM Gateway Changelog"
link: "https://llmgateway.io/changelog/claude-fable-5-access-suspended"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Claude Fable 5 Access Suspended

## Provenance

Read the original complete changelog item, found while tracing downstream effects of the June 2026 suspension. It calls the reason a usage-policy matter; this note does not silently replace that stated reason with the developer's government-directive account.

## Who is behind it

Gateway supplier reporting its own route configuration and promoting replacement models. No customer validation or traffic logs accompany its claim that recommended models are drop-in options.

## Facts

- The gateway says it immediately suspended Fable 5 through both Anthropic and AWS Bedrock routes; directly pinned requests return HTTP 410. Exact anchor: "Model claude-fable-5 has been deactivated" (What changed). As of 2026-06-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Its routing excludes the withdrawn model, including as a fallback destination. Exact anchor: "Routing and model-selection logic skips the model automatically" (What changed). As of 2026-06-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

## Views

- LLM Gateway recommends moving pinned traffic to Opus 4.8 or Claude 3.7 Sonnet and claims compatible context, tools and structured outputs (What you should do). This is an unbenchmarked vendor substitution recommendation; task quality, constraints and customer execution were not measured. ^v1

## Summary

This record illustrates the operational difference between losing a host and losing a model. Selecting another provider of Fable 5 was unavailable through this gateway because both routes were disabled. Routing could avoid choosing the model, while applications explicitly pinning it received a permanent-deactivation error and had to use another model.

It is corroborating evidence that a withdrawal propagated beyond the developer's own surface. It does not show how quickly customers changed their applications, how many possessed alternate-model chains, or whether substitutions preserved useful output. Nor does it establish that this gateway's stated usage-policy issue was legally identical to the government-directed suspension. The source supports route behavior directly and broader causal linkage only tentatively.

## Key numbers

- Two named host routes disabled; HTTP 410 for pinned calls, What changed (f1).

## Methods and limits

- No switch-time, usage/customer denominator, successful substitute completion count or restart timestamp.
- Model exclusion from automatic selection is different from automatically replacing every pinned application request.
