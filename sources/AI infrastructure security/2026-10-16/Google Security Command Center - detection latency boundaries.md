---
type: "source"
kind: "webpage"
title: "When to expect findings in Security Command Center"
author: ["Google Cloud"]
issued: "2026-10-15"
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/security-command-center/docs/concepts-scan-latency-overview?hl=en"
accessed: "2026-10-16"
license: "CC BY 4.0; code samples Apache 2.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When to expect findings in Security Command Center

**Provenance.** Original Google timing documentation, read in English through fetch-source with hl=en after the unparameterized route unexpectedly redirected to Portuguese. Last updated October 15, 2026. Covers several products; this note isolates event and agent threat detection.

**Who is behind it.** Google Cloud describes its own service behaviour. Operational expectation from a commercially interested provider, without a disclosed experiment or latency dataset.

## Facts

- For built-in/custom Event Threat Detection, "detection latencies are generally less than 15 minutes" measured "from the time a log is written" until a finding is available in Security Command Center (Latency in scans and finding availability). As read October 16, 2026; original provider expectation, no sample size, percentile or maximum guarantee. ^f1
- Agent Platform Threat Detection Preview has "Activation latency of up to 3.5 hours" for newly onboarded projects/organizations and "Detection latency of minutes" (same section). As read October 16, 2026; original provider specification. Onboarding and detection clocks are different. ^f2
- The agent watcher "can take up to one minute to start and collect" information (ongoing scan/monitoring discussion). As read October 16, 2026; original provider collection-start expectation, not a measured malicious-act-to-alarm interval. ^f3

## Views

- Google explains that activation, organization size, service-specific scan cadence and resource/configuration changes affect when findings appear. It directs operators to consider these intervals separately rather than treating all security findings as immediate. No probabilistic assurance is stated. ^v1

## Summary

The useful number is the Event Threat Detection log-to-finding interval. It begins after a log has been written and ends when a finding is available, so it omits any delay before the relevant action is logged, unsupported telemetry, failure to recognize a malicious pattern, customer notification/export delay and human triage. The page describes the interval as generally below fifteen minutes, with no measured distribution.

Agent runtime coverage has a different activation process. New projects or organizations can take up to three and a half hours to onboard, and a watcher needs time to begin collection. Once active, detection is described in minutes. These statements establish provider expectations and useful clock boundaries; they do not supply a detection rate or latency conditional on every kind of AI-agent misuse. The separate detector inventory determines which events can generate findings in the first place.

## Detection measures and limits

Detection/false-alarm rates and ground-truth labels: absent. TTD: provider timing claims only, with log-writing rather than first abuse as the Event Threat Detection start. Discoverer: Google provider service; finding availability differs from customer awareness or verified containment. [[Google Event Threat Detection - service-account and agent coverage limits]] records coverage conditions.
