---
type: "source"
kind: "post"
title: "Fin: Running a Reliable Service over Unreliable Parts"
author: ["Bhatt, Ketan"]
issued: "2025-08-08"
publisher: "Fin / Intercom"
link: "https://fin.ai/research/fin-running-a-reliable-service-over-unreliable-parts"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fin: Running a Reliable Service over Unreliable Parts

## Provenance

Read the complete substantive engineering article from the helper text and inspected the actual June 10 traffic and July success-rate figures. Found through downstream-provider outage searches. Intercom's official author page identifies Bhatt as Senior Product Engineer: https://www.intercom.com/blog/author/ketanbhatt/. Figure files are retained in logs/codex-1-api-outages-2026-10-15/.

## Who is behind it

An Intercom engineer describing production design and selected service measurements. This is both engineering disclosure and product-reliability marketing. No independent evaluation, customer sample or raw incident telemetry is supplied.

## Facts

- The operator reports moving Fin traffic from OpenAI to Anthropic during the June 10, 2025 outage. The token chart shows traffic continuing while its OpenAI series falls to zero for hours; it does not label switch latency or customer success. Exact anchor: "We moved traffic from OpenAI to Anthropic models" (Cross-model failover, figure caption). As of 2025-08-08. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- The operator says its cross-vendor capacity headroom can handle two to three times normal Fin traffic, supported by relationships with several major suppliers. Exact anchor: "two to three times" (Maintaining Buffer LLM Capacity). As of 2025-08-08. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- The July figure is captioned as uptime but actually labels a Rails-client request success rate and displays 99.96%; this is not automatically the monthly SLA metric. Exact anchor: "Success rate %" (July figure, inspected image). As of 2025-08-08. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- Bhatt argues that dependable inference requires vendor-agnostic routing, fallback across models when alternate hosts have insufficient capacity, and reserved capacity for critical Fin requests over background work. Reasoning: serving the same model on another host can be insufficient when every host fails or remaining quota cannot absorb demand; no numerical confidence stated. ^v1

- Bhatt warns that an AI-support outage can overwhelm human support teams, because some customers rely on Fin to resolve a large share of conversations (introduction). This is a plausible operational argument, not a measured staffing surge during the June incident. ^v2

## Summary

Fin provides a relatively strong case that a downstream business can keep substantial inference traffic flowing through an actual major-supplier outage. The article distinguishes serving one model through multiple hosts from replacing the model itself. It explicitly depicts the latter, moving from OpenAI models to Anthropic on June 10. Separate capacity pools protect Fin from background translation or other less important workloads, with one-way borrowing into the critical pool.

Continuity here required engineering, observability, supplier relationships and spare quota; changing a model identifier was only part of the preparation. The claimed capacity buffer is a useful concrete input to the cost of preparedness, although its price is undisclosed. The figures do not establish semantic equivalence, restored customer resolution rates, detection-to-switch latency or zero failed requests. The screenshot caption's uptime terminology is less precise than its displayed request-success metric. This supports feasible substitution for a prepared support application, while leaving the cost of simultaneously moving many organizations onto scarce replacement capacity unresolved.

## Key numbers

- 2–3× normal traffic: claimed capacity headroom, buffer-capacity section (f2).
- 99.8% monthly uptime target: introduction; a contractual target, not measured incident performance.
- 99.96% displayed Rails-client success rate: July figure (f3); denominator and SLA mapping unspecified.

## Methods and limits

- Token traffic is not completed support resolutions; caption identifies the alternative as Anthropic but the graph's other series lack a full legend.
- No precise failover interval, affected-customer count, quality regression, redundancy spend or fleetwide adoption denominator.
- The article says increasingly automated failovers and future chaos testing; do not assume every observed transition was fully automatic.
