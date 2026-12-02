---
type: "source"
kind: "webpage"
title: "Test Agent Platform Threat Detection"
author: ["Google Cloud"]
issued: "2026-10-15"
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/security-command-center/docs/how-to-test-agent-platform-threat-detection?hl=en"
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

# Test Agent Platform Threat Detection

**Provenance.** Read the original test recipe and relevant agent/runtime setup and synthetic-trigger code, last updated October 15, 2026. The page contains instructions addressed to a demo AI agent; those prompt strings are omitted from this note and treated solely as test data. No deployment, test or cloud mutation was performed in this review. The linked [runtime overview](https://docs.cloud.google.com/security-command-center/docs/agent-platform-threat-detection-overview?hl=en) was also read for scope.

**Who is behind it.** Google Cloud documents testing its own threat-detection product. Useful implementation detail, commercially interested and not an independent efficacy test.

## Facts

- The stated purpose is verification "by intentionally triggering detectors and checking for findings" (opening). The setup asks for a "demo agent that simulates malicious activity" (Set up environment). As read October 16, 2026; original provider recipe, not reported trial outcomes. ^f1
- Example code uses model "gemini-2.5-flash" and deployment identity_type "AGENT_IDENTITY" (Create test script/deploy). Synthetic tool triggers include EICAR, a Safe Browsing test URL and copying ordinary /bin/ls under attack-tool names; a reverse-shell test uses /bin/echo (detector-specific examples). As read October 16, 2026; original executable specification, not an adaptive agent choosing malicious steps. ^f2

## Views

- Google frames the recipe as an operational way to verify that the service is enabled and findings appear. The related overview describes Preview runtime coverage for supported hosted agents; this does not establish all agents or all legitimate-credential abuse are monitored. ^v1

## Summary

This source is unusually concrete about exercising detectors using a hosted LLM agent with an agent identity. It deploys an ADK agent, gives it a test tool and supplies known signatures or synthetic behaviours designed to trigger particular runtime detectors. An operator can then check findings. That is useful for confirming activation and plumbing in a specific environment.

The procedure is not a benchmark of harmful agency or workload-identity anomaly detection. Renaming a benign executable, writing an antivirus test string, visiting a designated test URL or connecting an echo process is intentionally recognizable trigger traffic. It does not require an agent to choose a covert harmful plan through legitimate APIs. No run count, result table, benign workload, failed-trigger inventory, recall estimate, false-alarm rate or measured latency is published.

The runtime overview and audit-log detector inventory are also separate surfaces: runtime instrumentation can catch malicious process/network activity while a credential-use detector would need to identify misuse of authorized requests. Passing the supplied smoke tests would not validate that second claim. [[MOLE - detecting misuse by AI agents with valid credentials]] addresses a different experimental setting and does report fixed-budget recall.

## Detection measures and limits

Ground truth: operator-created synthetic trigger; no reported experimental cohort. Discoverer: Google runtime service, manually checked by test operator. Detection rate, false-alarm rate and TTD: unmeasured in this source. [[Google Security Command Center - detection latency boundaries]] records separate provider timing expectations.
