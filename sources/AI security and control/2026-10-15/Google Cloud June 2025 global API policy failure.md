---
type: "source"
kind: "report"
title: "Multiple GCP products are experiencing Service issues."
author: ["Google Cloud"]
issued: "2025-06-13"
publisher: "Google Cloud Service Health"
link: "https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Multiple GCP products are experiencing Service issues.

## Provenance

Read the June 13 full incident report, June 12 mini report and subsequent product-recovery updates in the fetched incident record. Found while tracing Gemini and Claude disruption in GitHub. Present-day navigation relabels some products; the historical affected-services list explicitly names Vertex Gemini API.

## Who is behind it

Google reports its own cloud incident. It has direct infrastructure visibility and commercial incentives; underlying traces are not released. This is a broad cloud/control-plane failure, not exclusively a model API outage.

## Facts

- A globally replicated quota-policy update caused Service Control crash loops and external API errors; Vertex Gemini API appears in the affected-products list. Exact anchor: "replicated globally within seconds" (Full report: What happened?; mini-report affected products). As of 2025-06-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Core recovery began after the bypass rollout; the larger-region restart herd prolonged recovery to roughly 2h40. Individual products retained residual effects; the enclosing record ends at 18:18 PDT. Exact anchor: "Within 40 minutes" (Full report: What happened?; incident header). As of 2025-06-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- The status publisher was also impaired, delaying the first public incident report by about an hour; some customers lost their own monitoring signals. Exact anchor: "Cloud Service Health infrastructure being down" (How did we communicate?). As of 2025-06-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- Google proposes isolating Service Control functions, staged propagation of global metadata, feature flags, randomized exponential backoff, and monitoring/communication that survives a cloud failure (full report). No evaluated post-fix effectiveness is supplied. ^v1

## Summary

The triggering data replicated faster than ordinary regional binary rollouts could contain the failure. Recovery depended on bypassing the new quota check; restarting tasks then overloaded their backing datastore in a large region. This is a useful example of several nominally separate regions sharing a failure-inducing control path.

The record contains multiple clocks. The June 12 mini-report describes a three-hour principal incident, while the full enclosing status interval is 10:51–18:18 PDT and some product-specific tails lasted after core API serving recovered. Vertex Online Prediction is reported fully recovered at 18:18. Existing streaming and IaaS resources were described as unaffected in the mini-report; new external API requests were not. GitHub's simultaneous Gemini/Claude degradation is consistent with shared hosting exposure but names only a model provider. Provider labels alone therefore do not establish independent backup infrastructure. Neither Google nor GitHub quantifies the fraction of organizations that successfully switched models.

## Key numbers

- About 40 minutes to start regional recovery; up to about 2h40 for core large-region recovery, full report (f2).
- Three-hour principal mini-report interval, versus 7h27 enclosing 10:51–18:18 status interval; distinct scopes.
- About one hour before initial public status report, communication section (f3).

## Methods and limits

- Broad cloud outage; do not attribute every affected business to Gemini dependency.
- Header, mini-report and product-specific endpoints differ; these are not interchangeable downtime estimates. No aggregate downstream costs or failover counts.
