---
type: source
kind: webpage
title: "How long do you store my organization’s data?"
author: ["Anthropic"]
issued: 2026-07-01
publisher: "Anthropic Privacy Center"
link: "https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data"
accessed: 2026-10-12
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

# How long do you store my organization’s data?

**Provenance.** Official commercial-product policy, read completely on 2026-10-12; found through retention searches.

**Who is behind it.** Anthropic describes its own service. Policy is not an independent audit.

## Facts

- API inputs/outputs are deleted "within 30 days" except agreed terms, controlled stateful services, enforcement or law (Standard Retention Timeframe). As of page date; original policy. ^f1
- Flagged content has separate ceilings: "up to 2 years" for inputs/outputs and "up to 7 years" for classification scores (Usage Policy Violations). Same date; original. ^f2
- Saved commercial chats/coding sessions persist for product continuity; deletion removes history immediately and backend copies within 30 days (Standard Retention Timeframe: "retain your chats and coding sessions"). Same date; original. ^f3

## Views

- Anthropic justifies saved state through continuity of service; confidence is not stated. ^v1

## Summary

The policy separates ordinary API processing, saved commercial conversations and enforcement records. The numerical ceilings in Facts refer to different objects and conditions. Its Covered Models link leads to a separate model-specific policy: [[Anthropic Covered Models - Retention and Review]]. ZDR scope and persistent agent state are further explained in [[Claude API Data Retention - Stateful Agents and ZDR Boundaries]].

**Library inference.** A useful incident evidence inventory should name the object retained, its custodian, its expiry trigger and the party able to retrieve it. A statement about backend deletion is insufficient to decide whether an independent investigator can reconstruct a run. Conversely, a saved conversation visible to a customer need not contain every dispatched action or external effect.

Classification scores can support a later account of the provider's assessment while failing to recover the original content. Investigators should therefore distinguish an alert's surviving metadata from the artifact that generated it. They also need to establish whether an incident flag occurred before routine deletion; the existence of an enforcement exception does not itself guarantee a preservation hold for a particular incident.

Incident-learning compact, the practical question is whether a contracted export and hold can activate promptly enough to preserve relevant runs, including linked downstream actions. That proposed workflow requires separate validation; this page supplies no completeness, delivery or access test.

## Key numbers

- 30 days ordinary API deletion; flagged content two years and scores seven years (^f1–^f2).

## Methods and limits

Policy snapshot; no backend test or executed customer contract.
