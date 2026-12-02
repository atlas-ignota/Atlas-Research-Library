---
type: "source"
kind: "report"
title: "GitHub Availability Report: June 2025"
author: ["Oleksy, Jakub"]
issued: "2025-07-16"
publisher: "GitHub Blog"
link: "https://github.blog/news-insights/company-news/github-availability-report-june-2025/"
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

# GitHub Availability Report: June 2025

## Provenance

Read the June 12 incident section and nearby June 5/17 sections in the original monthly report. Published July 16 and updated July 18, 2025. Found through Google outage/downstream search.

## Who is behind it

GitHub's own retrospective. The affected supplier is unnamed; coincidence with Google's June 12 outage and affected model families is strong triangulation, not an explicit provider identification in this text.

## Facts

- From 17:55–21:07 UTC on June 12, Copilot experienced Gemini unavailability and lower Claude availability, with chat errors, latency and interruptions across VS Code, JetBrains and Copilot Chat. Exact anchor: "unavailability for Gemini models and reduced availability for Claude models" (June 12 17:55 UTC). As of 2025-06-12. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- GitHub mitigated by disabling affected endpoints. The report does not identify substituted models or a switch timestamp. Exact anchor: "temporarily disabling the affected provider endpoints" (June 12 17:55 UTC). As of 2025-06-12. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

## Views

- GitHub proposes better outage playbooks, monitoring and alerting to reduce detection/mitigation delay (June 12 remediation); no measured improvement or stated confidence. ^v1

## Summary

This is a downstream operator account of two model families becoming impaired together in a single product. Its 3h12 window measures reported Copilot degradation, not an individual request duration or the duration of Google's whole incident. The observed response was to remove unhealthy endpoints. It may have preserved some use of remaining routes, but the report does not show whether users were automatically reassigned to another model or asked to choose one.

The surrounding June 5 incident shows a different dependency: internal GitHub Actions failure cancelled coding-agent sessions. Those figures should not be credited to the June 12 model-provider failure. This distinction matters when mapping what a model suspension breaks: some agent outages come from orchestration dependencies rather than unavailable inference.

## Key numbers

- 3h12: 17:55–21:07 UTC, June 12 section (f1).

## Methods and limits

- No request/customer denominator, identified backup, exact reroute latency or financial-loss estimate.
- Do not import June 5's 60% coding-agent cancellation statistic into June 12.
