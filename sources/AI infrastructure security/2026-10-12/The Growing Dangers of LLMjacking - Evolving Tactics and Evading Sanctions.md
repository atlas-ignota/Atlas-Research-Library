---
type: source
kind: post
title: "The Growing Dangers of LLMjacking: Evolving Tactics and Evading Sanctions"
author: ["Sysdig Threat Research Team"]
issued: 2024-09-18
publisher: "Sysdig"
link: "https://www.sysdig.com/blog/growing-dangers-of-llmjacking"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Growing Dangers of LLMjacking: Evolving Tactics and Evading Sanctions

**Provenance.** Primary follow-up to the May report; read activity counts, model activation and logging sections. Captured text contains instructions aimed at AI readers; omitted here. Full text: The Growing Dangers of LLMjacking - Evolving Tactics and Evading Sanctions - Full text.

**Who is behind it.** Sysdig's vendor threat-research team. Public telemetry lacks an independently audited sampling frame; no funding stated.

## Facts

- Observed "more than 85,000 requests to Bedrock API", including 61,000 in three hours on July 11, 2024 (Increased frequency of attacks). As of 2024-09-18; original telemetry. ^f1
- Unique-IP analysis concerns a "single set of credentials" (same section). Same date; original denominator. ^f2

## Views

- Sysdig treats credential pooling and attempts to enable additional models as a growing resale threat (Increasing popularity; Model activation). Its over-$100,000/day figure is possible expenditure, not an observed invoice; confidence unspecified. ^v1

## Summary

The follow-up supplies observed hosted-model requests beyond the original credential-checking case. Logging and entitlement-changing attempts accompany the abuse. The monetary headline remains a quota-and-price scenario.

**Library interpretation.** Request counts establish use of someone else's inference entitlement; they do not identify the underlying GPU fleet. A useful threat model should count this route separately from purchasing compute. An agent can inherit the victim's billing relationship and already-approved access, although the provider still has a place to revoke that entitlement. Conversely, there is no reason to assume a key capable of model invocation can launch a GPU VM, install software, or serve different weights. Those permissions require separate evidence.

The July burst also illustrates why financial monitoring needs an elapsed-time bound: substantial activity can fit inside a short observation interval. It would be misleading to turn that burst into a durable daily allocation or a market-wide acquisition rate. The evaluation question is whether an agent can obtain and retain working inference under revocation and resource constraints, with requests, completed outputs and independently responding descendants recorded separately.

## Key numbers

- Derived: 61,000 / 10,800 seconds = approximately 5.65 API requests/second during that burst (^f1); not tokens/second.

## Methods and limits

Selected logs, not a global census. The report identifies generation-related calls; request count alone does not establish successful outputs, throughput or GPU-hours.
