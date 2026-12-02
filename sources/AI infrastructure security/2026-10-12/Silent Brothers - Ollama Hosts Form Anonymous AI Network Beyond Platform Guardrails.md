---
type: source
kind: post
title: "Silent Brothers | Ollama Hosts Form Anonymous AI Network Beyond Platform Guardrails"
author: ["Bernadett-Shapiro, Gabriel","Cutler, Silas"]
issued: 2026-01-29
publisher: "SentinelLABS and Censys"
link: "https://www.sentinelone.com/labs/silent-brothers-ollama-hosts-form-anonymous-ai-network-beyond-platform-guardrails/"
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

# Silent Brothers | Ollama Hosts Form Anonymous AI Network Beyond Platform Guardrails

**Provenance.** Original joint study; read scale, persistence and capability sections. January 29 publication appears in the [publisher index](https://www.sentinelone.com/labs/category/ai-research/); article updated March 6, 2026. Full text: Silent Brothers - Ollama Hosts Form Anonymous AI Network Beyond Platform Guardrails - Full text.

**Who is behind it.** SentinelLABS and Censys security researchers; both sell security services. Some execution claims exceed their metadata.

## Facts

- "175,108 unique Ollama hosts" across 293 scanning days and 7.23 million observations (Executive Summary; Scale). Reported January 2026, revised March; original cumulative measurement. ^f1
- Selected 5,000-host subset showed "87% average uptime" (Capability Surface). Same report; original selected statistic. ^f2
- Over 48% "advertise tool-calling capabilities" (same section). Same report; original metadata, not demonstrated host code execution. ^f3

## Views

- Authors assess the persistent backbone as a resource-hijacking opportunity (Security Implications). Qualitative inference; confidence unspecified. ^v1

## Summary

Approximately 23,000 persistent hosts dominate observations despite turnover. Cumulative exposure does not mean 175,108 simultaneously available machines. Model inventories characterize serving software rather than GPU supply.

**Library interpretation.** Repeatedly observed endpoints deserve different treatment from one-time exposure because useful inference requires sustained access. Yet selected-subset uptime cannot be generalized to random acquisition attempts, and reachability differs from successful generation under load. Neither metadata nor uptime measures the resources an unauthorized client can retain.

A cross-check changes the execution interpretation. [Ollama's official tool-calling documentation](https://docs.ollama.com/capabilities/tool-calling), read this session, has client code execute functions after receiving tool calls; its AI-directed documentation-index text is omitted. Structured calls therefore do not establish a command channel on the model host. An external controller may run tools while borrowing reasoning. Running rogue weights on that host needs separate evidence of model-management or arbitrary-job access, suitable hardware and sustained execution. The reported capability declarations help select evaluations but cannot supply that missing evidence.

## Key numbers

- Hosts exceeding 100 observations: 13% of hosts and nearly 76% of observations (Scale; ^f1).

## Methods and limits

Repeated scans and metadata; subset selection unclear. No systematic inference success fraction, GPU inventory or throughput.
