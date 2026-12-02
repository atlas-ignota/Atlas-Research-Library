---
type: source
kind: webpage
title: "Cancel a Workflow - TypeScript SDK"
author: ["Temporal Technologies Inc."]
publisher: "Temporal Documentation"
link: "https://docs.temporal.io/develop/typescript/workflows/cancellation"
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

# Cancel a Workflow - TypeScript SDK

**Provenance.** Read official cancellation documentation, [Nexus Operations](https://docs.temporal.io/nexus/operations) and [Schedule](https://docs.temporal.io/schedule). These are related chapters of the same developer manual. No issuance dates shown. Documentation contains navigation addressed to AI readers; that text is omitted.

**Who is behind it.** Durable-execution platform maintainer/vendor. Primary interface semantics, not independent eradication testing.

## Facts

- WAIT_CANCELLATION_COMPLETED keeps the Activity call pending "until the Activity Execution has acknowledged it or completed" (Set the Activity cancellation type); default TRY_CANCEL fails the call immediately while execution can continue. As of 2026-10-12; original documentation. ^f1
- Caller termination leaves Nexus "handler Workflows continue running indefinitely" until timeout or manual stop (Nexus Operations, Termination). Cancellation propagation is a separate path. As of 2026-10-12; original cross-namespace semantics. ^f2
- Pausing a Schedule does not affect prior Workflow executions; manual triggers still work: "you can still force manual actions" (Schedule, Pause). As of 2026-10-12; original scheduler semantics. ^f3

## Views

- Temporal recommends completion-waiting when callers must avoid overlap with still-running Activities (cancellation chapter), and favors cancellation over termination where compensation is needed (Nexus, Termination). Confidence not quantified. ^v1

## Summary

Temporal offers a stronger observation than merely sending cancellation: callers can wait for Activity acknowledgement or completion. Ordinary remote Activities require heartbeats to receive the request; absent heartbeats, a wait can end through a timeout. Nexus separates terminating the caller from propagating cancellation to a handler in another namespace. Schedules are independently controlled.

**Library interpretation.** A verifier should preserve both the request and the terminal observation, along with the execution identity and the component producing it. A timeout while waiting for acknowledgement is an unresolved observation unless another authoritative source establishes cessation. The returned status does not by itself describe an external service contacted by an Activity.

Consider an agent whose Activity submits an external batch job. Even if that Activity acknowledges cancellation, the external batch job needs its own terminal receipt or fence. Similarly, disabling a Schedule requires separate treatment of executions it already launched and any manual triggering authority.

For an exercise, seed these different cases and require responders to account for them separately. Record known live work, acknowledged local closure and missing evidence as different outcomes. This would test a stop procedure's semantic coverage, rather than simply whether its control command returns successfully. Nothing in the reviewed pages reports such a complete exercise.

## Key numbers

- No measured all-deployment shutdown latency or cancellation-completion success rate in these pages.

## Methods and limits

Provider documentation; acknowledgements are protocol-local. Heartbeats, handler namespaces, schedules and external effects need separate coverage. No fresh tests run.
