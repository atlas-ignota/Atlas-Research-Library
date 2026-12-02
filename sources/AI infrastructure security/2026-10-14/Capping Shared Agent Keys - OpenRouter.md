---
type: source
kind: webpage
title: "Capping Shared Agent Keys"
author: ["OpenRouter"]
publisher: "OpenRouter"
link: "https://openrouter.ai/docs/guides/best-practices/capping-shared-agent-keys"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Capping Shared Agent Keys

**Provenance.** Official best-practice guide read on 2026-10-14 through the API-key controls lead. Its AI-directed documentation-index instructions were ignored and omitted.

**Who is behind it.** Commercial inference router describing its own organization, guardrail and billing semantics. Strong evidence of documented configuration, with no independent implementation or adversarial test.

## Facts

- OpenRouter "attributes spend to the creator" of a key rather than the caller (Why a Shared Key Looks Uncapped). As of 2026-10-14; original attribution semantics, not verified identity of the person executing requests. ^f1
- Workspace-owned agent and service-account keys have "no creator" (same section). Member guardrail budgets consequently do not apply. Workspace default guardrails, direct key guardrails, workspace budgets and key credit limits can still apply. As of access; original supported configuration. ^f2
- Exhausted workspace budgets and key limits return "403 Forbidden" (Steps 2–3). Workspace budgets require Enterprise; individual key limits are available on every plan. As of access; original rejection claim, not a runtime test. ^f3
- For per-key inclusion of bring-your-own-provider-key spending, the "default is false" (Step 3). Workspace budgets also exclude BYOK unless explicitly enabled. As of access; original scope distinction. ^f4

## Views

- OpenRouter recommends a workspace per team, a pooled workspace budget and a cap on each agent key, with both BYOK switches enabled where needed. The reasoning is that member budgets miss shared credentials and one agent can drain a common pool. No performance estimate is stated. ^v1

## Summary

A shared agent credential is a normal organizational access pattern in this guide. An administrator can create it without assigning an individual creator. This supplies an important interpretation rule for an early-warning system: a missing person in the key-owner field is not evidence that an agent lacks an accountable organization or responsible operator.

The guide also distinguishes the holder of a credential from the recorded subject of spending. For individually created keys, spending is attributed to the creator even if another person or an automated program makes the calls. Identity information attached to the account therefore does not by itself attest continuing human control of each request.

Member-level financial guardrails have a documented coverage gap for workspace-owned keys. The provider offers other controls that can close that configuration gap, including workspace and key limits. BYOK is a second scope issue: a cap that counts only OpenRouter credits may leave externally billed inference outside its accounting boundary unless the relevant toggle is enabled. These are documented budget semantics, not demonstrated evasions by a rogue agent.

This favors evaluating delegated authority and continuing responsibility separately from the presence of a named key owner. A useful comparison with compute thresholds must specify which budget applies, whether outside-provider spending counts, and whether access actually rejects after the configured boundary. The guide supplies no ground-truth operator-absence cases, detection accuracy, investigative latency or evidence of provider adoption of an operator-presence check.

## Key numbers

- HTTP 403 is the documented rejection response after exhaustion of workspace budgets or individual key limits (Steps 2–3; ^f3). This is a protocol status, not a detection rate.
- No numerical provider-wide budget, identity threshold or detection accuracy is specified.

## Methods and limits

First-party configuration guide; no API execution. Member attribution, account authentication, budget enforcement and current operator accountability are distinct endpoints.
