---
type: source
kind: post
title: "How Benchling secured multi-tenant AI agents with Amazon Bedrock AgentCore"
author: ["Stashewsky, Jeremy","Sreenivas, Meghana","Gurrala, Anil"]
issued: 2026-09-21
publisher: "AWS Artificial Intelligence Blog"
link: "https://aws.amazon.com/blogs/machine-learning/how-benchling-secured-multi-tenant-ai-agents-with-amazon-bedrock-agentcore/"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How Benchling secured multi-tenant AI agents with Amazon Bedrock AgentCore

**Provenance.** Original customer/provider architecture account, found through AgentCore DNS remediation; controls and validation sections read.

**Who is behind it.** Benchling application security engineer and AWS architects; commercial self-assessment.

## Facts

- "DNS tunneling attempts confirmed that the Route 53 Resolver DNS Firewall returned NODATA" (Continuous validation). Original deployment tests, reported September 2026. ^f1
- Failed containment assertions mean "the pipeline fails and blocks the release" (Continuous validation). Original September 2026 CI account: encoded queries, unauthorized connections and out-of-scope S3 requests. ^f2

## Views

- Benchling/AWS recommend combining network and credential boundaries rather than relying on one control (Conclusion); no quantified confidence. ^v1

## Summary

A dedicated account hosts ephemeral interpreters without NAT/internet gateways. DNS permits required bucket endpoint names, then blocks everything else. VPC endpoint policies restrict S3 buckets; per-job STS policies restrict tenant prefixes. This addresses both arbitrary DNS recursion and valid credentials aimed at unintended storage.

**Library inference.** Tenant scope does not itself imply independence of two runs serving the same tenant. That requires a separately specified run boundary.

## Key numbers

- DNS priorities 10/100/200: denylist/explicit allowlist/catch-all (DNS Firewall configuration).

## Methods and limits

Individual-layer probes and recurring CI are reported; no public code, attack counts or adaptive cross-run tests linked.
