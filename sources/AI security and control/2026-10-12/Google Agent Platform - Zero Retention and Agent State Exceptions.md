---
type: source
kind: webpage
title: "Gemini Enterprise Agent Platform and zero data retention"
author: ["Google Cloud"]
issued: 2026-10-09
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention"
accessed: 2026-10-12
license: "CC BY 4.0; code samples Apache 2.0"
tier: 2
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gemini Enterprise Agent Platform and zero data retention

**Provenance.** Read current data-retention, agent-product and cache sections on 2026-10-12; displayed October 9 update.

**Who is behind it.** Cloud provider's own feature policy, not an independent record-recovery study.

## Facts

- Customer request-response logging is "disabled by default"; enabling it writes selected requests/responses to BigQuery (Customer data retention). As of update; original. ^f1
- Interactions API storage defaults to true; "explicitly set `store = false`" for ZDR (same section). Same date; original. ^f2
- Deep Research retains prompts/session data seven days; "This feature cannot be disabled" (Agent products). Same date; original. ^f3
- Default Gemini in-memory caching has "24-hour TTL" and is not at-rest storage (In-memory data caching). Same date; original. ^f4
- Search grounding stores derived query/context logs for "up to three (3) days"; Maps grounding stores prompts/context/output for 30 days, with no disabling option for either feature (Customer data retention). Same date; original, distinct from older Vertex wording. ^f5

## Views

- Google says ZDR requires feature-specific actions rather than one universal setting (Customer data retention); confidence unstated. ^v1

## Summary

This page separates customer logging, stored interaction state, managed-agent state and transient caches. Its current Search grounding provision concerns derived queries/context stored for up to three days; Maps grounding has a separate 30-day term. These differ from older Vertex guidance encountered in search results. The provider's ordinary and advanced abuse logging are documented separately in [[Google Agent Platform - Abuse Logging and Advanced AI Retention]].

**Library inference.** ZDR is a collection of scoped processing choices. A reviewer should ask which exact feature created each retained object and which artifact is actually retrievable. A cache's existence is not evidence that a supported forensic acquisition method exists, particularly given the prior library search's GPU-memory limits.

Disabling customer logging can remove the simplest customer-controlled history while leaving state required by another feature. Conversely, retained session state can enable recovery without capturing every infrastructure event. An evidence inventory should therefore distinguish replay or resumption data from an independent record of dispatched actions.

A practical incident compact would specify how agent state is exported before its feature-specific expiry and which downstream artifacts must accompany it. It should also test whether customer deletion changes access immediately and whether external tool data remains available.

The important acceptance question is whether investigators can reconstruct a known workflow after a realistic delay. These policy terms describe potential evidence lifetimes; they do not measure the completeness or integrity of such reconstruction.

## Key numbers

- Deep Research seven days; cache 24 hours (^f3–^f4).

## Methods and limits

Policy/configuration snapshot; no live request, retention test or GPU acquisition.
