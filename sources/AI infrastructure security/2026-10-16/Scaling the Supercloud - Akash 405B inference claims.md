---
type: "source"
kind: "post"
title: "Scaling the Supercloud"
author: ["Horn, Zach"]
issued: "2025-01-09"
publisher: "Akash Network"
link: "https://akash.network/blog/scaling-the-supercloud/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Decentralized GPU capacity and utilization evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scaling the Supercloud

**Provenance.** Official annual retrospective, original fetched article read; found by following references to large-model hosting.

**Who is behind it.** Akash marketing/ecosystem author Zach Horn, reporting the network’s own performance. Promotional language and forecasts are not independent measurements.

## Facts

- The AkashChat paragraph says it served “Llama 3.1 (8B, 70B, and 405B)” and processed over 15 billion tokens by end-2024. Original operator claim; tokens are aggregate across models, not 405B throughput. ^f1
- The Venice.ai subsection names “Llama 3.1 405B” and attributes inference to Akash GPUs. It gives no GPU topology, precision, latency or per-model request count. As of January 2025; original ecosystem self-report. ^f2

## Views

- Horn treats growing spend and partner integrations as evidence decentralized infrastructure can support advanced AI workloads; confidence is promotional, without a controlled comparative test. ^v1

## Summary

This is a documented historical claim of 405B-model serving, stronger than merely listing compatible GPUs but weaker than an independently reproduced deployment. It links a named customer, Venice, to Akash inference and reports aggregate AkashChat tokens. The body says DeepSeek-V3 was still forthcoming; the page’s later FAQ presents it among offered models, so these passages should not be silently merged.

## Key numbers

- 405B model offered; more than 15 billion aggregate tokens by end-2024 (Fact 1).

## Methods and limits

Retrospective vendor report. No verified hardware allocation, weights identity, model-specific throughput or sustained serving test. Historical capability does not establish current availability.
