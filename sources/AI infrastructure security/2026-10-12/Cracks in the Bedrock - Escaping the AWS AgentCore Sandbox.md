---
type: source
kind: post
title: "Cracks in the Bedrock: Escaping the AWS AgentCore Sandbox"
author: ["Hadad, Ori"]
issued: 2026-04-07
publisher: "Palo Alto Networks Unit 42"
link: "https://unit42.paloaltonetworks.com/bypass-of-aws-sandbox-network-isolation-mode/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cracks in the Bedrock: Escaping the AWS AgentCore Sandbox

**Provenance.** Original disclosure; DNS proof, metadata scope and AWS response read. Author/date from Unit 42 archive checked by parallel reader.

**Who is behind it.** Unit 42 security researcher; original tests accompanied by vendor marketing.

## Facts

- After a secret-bearing DNS lookup, "our authoritative nameserver immediately received the query" (Phase 3). Original test disclosed November 2025; external receipt, not only successful resolution. ^f1
- Logging presigned URLs were "scoped, and not arbitrary" (Phase 4). Original observation/AWS response reported April 2026: fixed object keys, not unrestricted writes. ^f2

## Views

- AWS recommended VPC mode plus Resolver DNS Firewall (Mitigation); vendor guidance, no DNS-filter retest in this article. ^v1

## Summary

A sandbox permitting recursive DNS had an outbound data path despite direct-traffic restrictions. Runtime metadata exposure and intended interpreter credentials need separate treatment. The demonstrated query receipt is stronger than resolution alone; broad bidirectional/control claims lack comparable quantitative validation here. [[How Benchling secured multi-tenant AI agents with Amazon Bedrock AgentCore]] supplies separate tested prevention evidence.

## Key numbers

- November 17, 2025 disclosure; February 14, 2026 MMDS default changes (Disclosure Timeline).

## Methods and limits

Researcher-controlled server, narrative and figures; video not independently audited. No attack success denominator.
