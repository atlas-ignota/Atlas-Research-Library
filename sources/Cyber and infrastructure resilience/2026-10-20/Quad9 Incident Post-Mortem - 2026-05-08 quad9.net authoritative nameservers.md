---
type: "source"
kind: "report"
title: "Quad9 Incident Post-Mortem: 2026-05-08 quad9.net authoritative nameservers disruption"
author: ["Quad9"]
issued: "2026-05-11"
publisher: "Quad9"
link: "https://quad9.net/uploads/2026-05-08_quad9.net_authoritative_nameservers_disruption.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Quad9 Incident Post-Mortem: 2026-05-08 quad9.net authoritative nameservers disruption

**Provenance.** Imported from dot escher's Quad9 Incident Post-Mortem - 2026-05-08 quad9.net authoritative nameservers disruption.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Preserve the “sometime after” qualifier on first-failure prose. Omit table-only 17:18 resolution and derived intervals unless the page image is checked.

**Who is behind it.** Operator-written version 2 postmortem with reputational interests; independent telemetry and causal attribution not checked.

## Facts

- Quad9 attributes a failed zone-validation pipeline change to inaccurately documented legacy configuration and maintenance. Exact excerpt: "legacy configuration that was not correctly documented" (Summary; Incident, p.1). As of 2026-05-08; Original author report or experiment; not independently replicated. ^f1
- Incident prose places the first recorded failures sometime after 15:50 UTC. Exact excerpt: "sometime after 2026-05-08 15:50 UTC" (Incident, p.1). As of 2026-05-08; Original author report or experiment; not independently replicated. ^f2
- The coordinated solution was implemented at 16:31 UTC when zone data was restored. Exact excerpt: "a solution that was implemented at 16:31 UTC when the zone data was restored" (Incident, p.1). As of 2026-05-08; Original author report or experiment; not independently replicated. ^f3
- Full recovery was observed at 16:45 UTC; this differs from first failures, fix installation and administrative closure. Exact excerpt: "Full recovery was observed at 16:45 UTC." (Incident, p.1). As of 2026-05-08; Original author report or experiment; not independently replicated. ^f4
- Other zones and recursive services remained operational; new name-based encrypted connections were affected while existing ones could persist. Exact excerpt: "Other zones and recursive services remained operational." (Impact, pp.1–2). As of 2026-05-08; Original author report or experiment; not independently replicated. ^f5

## Views

- Quad9: Planned better-instrumented authoritative infrastructure may reduce this fault path. Reasoning: The expected prevention is qualified by “we hope”, rather than a measured post-change result. Confidence/limits: Not quantified. ^v1

## Summary

Quad9 distinguishes its affected quad9.net authoritative zone from recursive services that continued operating. It attributes validation failure to maintenance altering unclearly documented legacy configuration. Incident prose places first failures sometime after 15:50 UTC, the restoring fix at 16:31, and observed full recovery at 16:45. Named encrypted-connection setup could fail while existing connections and other zones continued. These are operator-reported milestones, not interchangeable outage-duration measures. Proposed instrumentation and architecture changes are plans without an independent recurrence test or causal validation.

## Key numbers

- Quad9 attributes a failed zone-validation pipeline change to inaccurately documented legacy configuration and maintenance. (Summary; Incident, p.1).
- Incident prose places the first recorded failures sometime after 15:50 UTC. (Incident, p.1).
- The coordinated solution was implemented at 16:31 UTC when zone data was restored. (Incident, p.1).
- Full recovery was observed at 16:45 UTC; this differs from first failures, fix installation and administrative closure. (Incident, p.1).

## Methods and limits

Complete two-page postmortem text read. Timeline alignment not visually checked, so 17:18 administrative resolution is omitted. No independent telemetry or remediation test.
