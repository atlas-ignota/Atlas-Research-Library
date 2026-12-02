---
type: source
kind: webpage
title: "Data controls in the OpenAI platform"
author: ["OpenAI"]
publisher: "OpenAI"
link: "https://developers.openai.com/api/docs/guides/your-data"
tier: 2
accessed: 2026-10-12
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction","Retention and access to AI agent incident evidence","Anonymous compute purchasing and know-your-customer controls","AI deployments outside operator control","Stolen compute and exposed AI inference servers","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data controls in the OpenAI platform

**Provenance.** Read official OpenAI documentation, especially Data retention controls, PSP/Safety Retention and image/file exceptions, using the OpenAI Docs skill. No issued date is displayed.

**Who is behind it.** Commercial model/API provider describing its own data and safety architecture. Policy documentation is not independent detection evidence.

## Facts

- Default abuse logs cover API use and can include prompts, responses and classifier metadata; retention is "up to 30 days" (Data retention controls), with legal/harm exceptions. Accessed 2026-10-12; original policy. ^f1
- Modified monitoring/ZDR require approval: "subject to prior approval by OpenAI" (same section). They exclude content from ordinary abuse logs with stated exceptions. Same date; original policy. ^f2
- PSP permits "automated safety monitoring" with ZDR (ZDR with Private Safety Processing); Safety Retention can restore retention/human review of classifier-flagged content for severe-risk investigation. Same date; original description. ^f3

## Views

- OpenAI frames logging and additional retention controls as ways to mitigate harmful use while preserving customer data protections; no operator-free-agent detection result is given. ^v1

## Summary

OpenAI's direct API documentation describes abuse-monitoring evidence rather than customer identity verification. Under the default policy, content and derived safety metadata may be retained for later enforcement. Approved exceptions change the retained evidence, and Private Safety Processing adds automated monitoring within a ZDR architecture. Potential CSAM image/file content can still be retained for manual review.

These distinctions prevent two incorrect shortcuts: lack of training use does not establish lack of safety monitoring, and lack of ordinary plaintext retention does not establish lack of any detection. The actual question is which signals remain available, how they are linked across requests, and what response follows an alert.

A useful assessment would separately measure an agent's access grant, payment acceptance, harmful-request detection, cross-request linkage, investigator access and termination. The source establishes policy provisions for some of those stages but supplies neither operator-attribution recall nor response latency. Detection of harmful requests and proof that no responsible operator exists are different outcomes.

The document also leaves normal purchasing identity outside this reading. It cannot support a universal government-ID claim. An authorized test would need current onboarding and model-specific access requirements as well as these retention settings. No API requests or transactions were made here.

## Key numbers

- Default abuse-monitoring retention up to 30 days (^f1); not a response-time guarantee.

## Methods and limits

Current policy snapshot. Reviewed selected safety sections, not every endpoint; retention and processing claims were not independently tested.

## Application state and incident evidence — codex-1, 2026-10-12

**Provenance of addition.** Read the current endpoint table and exceptions, especially Responses, stateful objects and caches. Official documentation snapshot; no API tests.

- Responses has a default "30 day Application State retention period", with response data stored at least 30 days when stored; ZDR forces store=false (Responses exception section). As of access; original policy. The table's None entry explicitly refers to exceptions and must not replace this rule. ^f4
- Conversations and agent objects retain application state "Until deleted" and are not ZDR eligible (endpoint table). Same date; original policy. This is separate from the 30-day abuse-log rule. ^f5
- Ineligible features "may still store application state" despite organization ZDR (Zero Data Retention). Same date; original policy. ^f6
- Background Responses stores polling data for "roughly 10 minutes"; longer retention depends on stated settings (Responses). Same date; original policy. ^f7
- Prompt caching can retain encrypted KV tensors on GPU-local storage until the "24-hour expiration" (Chat Completions). Same date; original architecture claim, not a validated forensic acquisition path. ^f8

**Library inference.** Review readiness requires separate inventories for abuse logs, retrievable state and caches; preservation and reviewer access need their own tested arrangements. See [[OpenAI Agents API - Trace Export and Evidence Limits]] and [[OpenAI Agents SDK - Default Tracing]].

