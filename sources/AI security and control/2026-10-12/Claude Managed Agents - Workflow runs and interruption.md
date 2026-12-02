---
type: source
kind: webpage
title: "Workflow runs"
author: ["Anthropic"]
publisher: "Claude Platform Docs"
link: "https://platform.claude.com/docs/en/managed-agents/workflow-runs"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Workflow runs

**Provenance.** Read run threads, Interrupt a session with runs open, and While a run is open directly; parallel reader checked these sections independently. No issued date shown; beta documentation as accessed October 12, 2026.

**Who is behind it.** Product provider's specification. No independent stop drill, incident record or latency distribution accompanies it.

## Facts

- A user.interrupt ends the agent's turn: "It ends no run." Runs may pause or continue, with events not necessarily revealing which (Interrupt a session with runs open). As of access date; original documentation. ^f1
- The prescribed workflow-stop request is a user.message "asking the agent to stop its runs"; stopped runs have a result type of stopped (same section). Same date; original specification. Individual run threads cannot be stopped by ID (A run's threads). ^f2
- Archive/delete "Might return 400" while a run is open, including paused runs; these operations might also succeed (While a run is open). A successful archive ends open runs; a successful delete emits no workflow-run end event. Same date; original specification. ^f3

## Views

No independently tested assessment.

## Summary

The page documents a hosted workflow hierarchy in which the client's turn interrupt does not necessarily terminate the work underneath it. A workflow can own several agent threads, and the client cannot simply select a thread ID and stop it through the described controls. The documented route instead includes communicating a stop request to the agent and handling pending tool calls. Archive or deletion has state-dependent behavior rather than being an unconditional emergency control.

**This lane's analysis:** this is concrete evidence that the word interrupt can denote a narrower action than an incident responder needs. It does not establish that a model would refuse a stop message; it establishes that the application should verify the documented outcome rather than equating the message with that outcome.

Evaluation-agreement question, the technical appendix should identify the exact unit being stopped. A contract that names a session but expects all workflows, subprocesses and external jobs to end can leave an operational gap even when both parties are complying with their own understanding. A run's ended/stopped result is useful evidence for that run; separate confirmation is needed for work beyond the documented runtime. This source offers a specification to compare with an agreement, rather than evidence about Irregular's harness.

## Key numbers

- HTTP 400 can reject archive/delete or configuration updates while runs remain open (^f3; While a run is open).
- No maximum stop-message-to-cessation interval is provided.

## Methods and limits

Documentation reading only. Beta behavior can change. No claim is made that the described messaging route is the provider's only internal control, or that an API-level stop rolls back completed external actions.
