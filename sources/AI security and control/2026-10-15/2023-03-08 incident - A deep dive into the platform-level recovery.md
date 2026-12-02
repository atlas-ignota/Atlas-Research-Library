---
type: "source"
kind: "post"
title: "2023-03-08 incident: A deep dive into the platform-level recovery"
author: ["Bernaille, Laurent"]
issued: "2023-06-16"
publisher: "Datadog"
link: "https://www.datadoghq.com/blog/engineering/2023-03-08-deep-dive-into-platform-level-recovery/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
imported-from: "inbox/dot escher 2026-10-15/2023-03-08 incident - A deep dive into the platform-level recovery.md"
status: unreviewed
standing: noncanonical
---

# 2023-03-08 incident: A deep dive into the platform-level recovery

## Provenance
Datadog's original engineering post, supplied as an Escher draft. Parallel reader checked header, platform-recovery narrative and takeaways; importer re-read the numerical and graph-interpretation passages. Charts and raw CloudTrail/metric data were not independently examined. Metadata comes from the byline and publication header.

## Who is behind it
Laurent Bernaille reports from Datadog's engineering team, with direct operational access and reputational incentives. This is an operator reconstruction of its own incident, rather than an independent recovery audit.

## Facts
- Autoscaling replaced failed-status instances: "AWS recreated tens of thousands of nodes" between 06:00 and 08:00 UTC (US1 platform recovery, Kubernetes compute capacity). Original account of 2023-03-08; exact affected-fleet denominator is absent. ^f1
- Three metrics clusters reached "6,000 nodes per cluster"; "more than 99 percent" of network-interface creation calls were rate-limited during 06:00–15:00 UTC (Unready nodes). Original account of 2023-03-08; selected graphs have missing data. ^f2
- Autoscaling was disabled across US1 at 16:31 UTC. The plotted zero is explained by "we lost the cluster-autoscaler metrics" (Increasing cluster capacity), rather than disappearance of nodes. Original account of 2023-03-08. ^f3

## Views
- Bernaille argues that regional isolation across cloud providers did not prevent a global correlated failure (Key takeaways), because shared OS/runtime/orchestration dependencies remained. The mechanism is illustrated by one incident; the post supplies no calibrated estimate of cross-cloud failure probability. ^v1

## Summary
This post reconstructs recovery from a large Datadog platform failure. Failed-status machines were terminated and automatically recreated, which generated substantial instance churn. Recovery then faced secondary bottlenecks, including network-interface API limits and unready Kubernetes nodes. Autoscaling could add registered capacity faster than the remaining platform dependencies could make it useful.

The control and observation endpoints matter as much as the large counts. Disabling autoscaling reduced creation pressure but also removed its metrics. A graph falling to zero therefore represented loss of a measurement stream, rather than proof that all resources had disappeared. CloudTrail and intake gaps also constrain how completely the plotted activity captures the incident. The author explicitly describes missing data and extrapolated intervals.

Datadog draws a broader lesson about shared software and orchestration dependencies persisting across otherwise isolated regions/providers. This is plausible mechanism evidence and useful operational experience, with a narrower evidentiary scope than an independent fleet census or a deliberately adversarial containment exercise.

## Key numbers
- Tens of thousands of recreated nodes, 06:00–08:00 UTC (Kubernetes compute capacity; f1).
- Three clusters, maximum 6,000 nodes each; over 99% interface-creation calls rate-limited during the reported interval (Unready nodes; f2).
- Autoscaling disabled 16:31 UTC, with associated metrics loss (Increasing cluster capacity; f3).

## Methods and limits
Retrospective operator narrative supported by selected telemetry/CloudTrail charts. Importer checked source prose, not chart pixels or raw logs. Missing intake/CloudTrail data and extrapolation limit completeness; this was not a hostile stop or restart-prevention experiment.
