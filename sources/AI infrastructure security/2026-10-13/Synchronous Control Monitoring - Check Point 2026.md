---
type: source
kind: post
title: "Synchronous Control Monitoring: Preventing Harmful Agent Actions in Real Time"
author: ["Mathys, Max"]
issued: 2026-09-15
publisher: "Check Point"
link: "https://blog.checkpoint.com/ai-security/synchronous-control-monitoring-preventing-harmful-agent-actions-in-real-time/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent trace integrity and monitorability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Synchronous Control Monitoring — Check Point

**Provenance.** Read the vendor's complete substantive implementation and evaluation post, found through asynchronous-monitoring searches.

**Who is behind it.** Max Mathys, Check Point senior ML engineer; promotes the employer's product. Benchmark measurements are self-reported; no independent audit, benign-action sample size or confidence interval supplied.

## Facts

- Benign-action FPR is "0.048% per action" (§Control Evaluations). September 2026; original vendor measurement, not per-session FPR. ^f1
- Monitoring added "0.2–0.6%" task time on SWE-bench Lite with Claude 3.5 Sonnet/OpenHands (§Latency Evaluations). September 2026; original measurement; repository table includes a 0.61% entry. ^f2
- Tool-call classification is "sub-100ms" (§Monitor Capabilities), with expensive context ingestion asynchronous. September 2026; original implementation/performance claim, not workload-kill latency. ^f3

## Views

- Mathys reports roughly tenfold attack-success reduction on DecodingTrust and recommends synchronous interception. Exact ASR chart values were not verified here. ^v1

## Methods and limits

Denied actions steer the agent, which continues running. Context selection and accumulation introduce separate assurance questions; no measured long-run capture-loss or descendant-stop rate is supplied.
