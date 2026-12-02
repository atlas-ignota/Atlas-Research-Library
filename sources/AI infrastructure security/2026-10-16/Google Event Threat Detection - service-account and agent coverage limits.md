---
type: "source"
kind: "webpage"
title: "Overview of Event Threat Detection"
author: ["Google Cloud"]
issued: "2026-10-15"
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview"
accessed: "2026-10-16"
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Overview of Event Threat Detection

**Provenance.** Read the original provider overview, detector table's service-account/agent rows and log-coverage sections through fetch-source. Last updated October 15, 2026. This is a versioned coverage inventory; detector names are not experimental findings.

**Who is behind it.** Google Cloud's product documentation for Security Command Center. Authoritative about advertised configuration/support and commercially interested; no independent monitoring-performance evidence is supplied.

## Facts

- Rules depend on particular logs; "Admin Activity audit logs are always written" (Event Threat Detection rules). Data Access log requirements are separately listed, and log types outside the supported inventory are not scanned. As read October 16, 2026; original provider specification, not assurance of complete tenant visibility. ^f1
- New API Method targets anomalous IAM service-account access. New Geography covers users/service accounts; New User Agent covers service accounts. The latter two say "This finding isn't available for project-level activations" (respective Persistence rows). As read October 16, 2026; original detector/configuration scope. ^f2
- Dormant Service Account Action defines inactivity as "more than 180 days" (Initial Access row); other rows cover leaked-key use, self-investigation and anomalous impersonation/multistep delegation. As read October 16, 2026; original coverage definition, not a 180-day detection delay or a measured catch rate. ^f3
- Generic suspicious-token-generation rows for implicit delegation, signJwt and cross-project token generation state "This rule is temporarily unavailable" (Privilege Escalation table). Separate AI-agent token-generation rows are listed, some as Preview. As read October 16, 2026; original snapshot. Listed generic rules should not be counted as currently operating merely because the technique appears in the table. ^f4

## Views

- Google describes combining threat intelligence, sliding-window profiling and machine learning to identify cloud threats (How Event Threat Detection works), and recommends enabling required logs and validating findings. These are product design/usage claims, not measured effectiveness against AI agents. ^v1

## Summary

This inventory is useful because it specifies machine-account behaviours directly: unusual API methods and user agents, geographic changes, dormant accounts waking up, leaked keys used, account introspection and changes in delegation chains. Agent-related entries extend this to token creation, metadata access, self-investigation and other activity. These are signatures or anomaly categories in cloud audit telemetry rather than a demonstrated semantic detector for arbitrary harmful agent goals.

The coverage conditions are material. Organization-level activation supports some detections that project-level activation does not; individual rules need particular Admin Activity or Data Access logs. The page also retains explicit temporarily-unavailable rules in the inventory. A count of technique names would therefore overstate active coverage. Agent-specific and generic rules can have different availability, even for similarly named token-generation behaviours.

The provider does not publish a labelled attack set or benign traffic denominator. No sensitivity, false-alarm rate or measured per-service-account latency follows from this catalogue. A separate timing page gives a generally-under-fifteen-minute log-to-finding expectation; that is an operational claim with a defined starting boundary, not evidence that all abuse is recognized within that interval. An actual agent runtime smoke-test recipe is recorded separately, with its distinct limitations.

## Detection measures and limits

Discoverer: Google provider service, with customer investigation of findings. Ground truth for performance: absent. Detection rate and false-alarm rate: unreported. Timing: see [[Google Security Command Center - detection latency boundaries]]; no study is provided here. Required logs, activation level, Preview labels and unavailable rules are coverage qualifiers, not quantified miss probabilities. [[Google agent threat detection tests - synthetic triggers without measured recall]] concerns runtime tests rather than this full control-plane detector inventory.
