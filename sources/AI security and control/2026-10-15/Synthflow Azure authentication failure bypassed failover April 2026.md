---
type: "source"
kind: "report"
title: "Degraded agent performance due to upstream Azure OpenAI incident (East US 2)"
author: ["Synthflow AI"]
issued: "2026-04-30"
publisher: "Synthflow AI Status"
link: "https://status.synthflow.ai/incidents/a38v3aas"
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

# Degraded agent performance due to upstream Azure OpenAI incident (East US 2)

## Provenance

Read the complete retrospective in the official status record. Found through downstream Azure OpenAI incident searches. The body explicitly supplies UTC times; page display timestamps appear one hour earlier, so calculations use the narrative impact interval.

## Who is behind it

Synthflow runs a voice-agent service and attributes this incident upstream to Azure. No separate matching Azure PIR or independent trace was recovered; attribution remains the downstream operator's diagnosis.

## Facts

- A subset of agents using certain Azure East US 2 GPT-4.1 deployments became unresponsive or delayed during authentication failures, April 30, 12:29–14:00 UTC. Exact anchor: "Agents not responding, elevated response latency, request timeouts" (Summary; Impact). As of 2026-04-30. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- The operator says recovery followed Azure restoration without a platform-side change. It then committed to expanding failover coverage to authentication errors and more immediate-failover conditions. Exact anchor: "No changes were required on our side" (Resolution; Follow-up actions). As of 2026-04-30. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

## Views

- Synthflow proposes broader failover triggers and better direct-provider notifications because public status dashboards lagged (Follow-up actions). These are prospective fixes, not measured proof that later authentication failures were covered. ^v1

## Summary

This 91-minute incident demonstrates the gap between possessing a failover mechanism and handling the failure that actually occurs. Authentication errors were returned even though Synthflow says its credentials and configuration had not changed. Traffic depending on that region remained impaired until the supplier recovered.

The report does not say all agents or all calls stopped. It does identify end-to-end calling as the affected component and commits to expanding automatic rerouting to this error category. For an emergency model suspension, the API error class matters: a router that treats deactivated-model or authorization errors as permanent client faults may never reach its healthy replacement.

## Key numbers

- 91 minutes: 12:29–14:00 UTC, Impact (f1).

## Methods and limits

- No affected-call fraction, customer count, lost-call cost or switch-time distribution.
- Post-incident plans do not prove executed remediation. Recovery on supplier restoration does not prove the platform lacked all other fallback capabilities.
