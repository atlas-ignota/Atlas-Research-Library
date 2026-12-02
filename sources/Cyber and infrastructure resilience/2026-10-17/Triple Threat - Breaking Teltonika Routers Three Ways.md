---
type: source
kind: post
title: "Triple Threat: Breaking Teltonika Routers Three Ways"
author: ["Moshe, Noam", "Gavrilov, Roni"]
issued: 2023-05-15
publisher: "Claroty Team82"
link: "https://claroty.com/team82/research/triple-threat-breaking-teltonika-routers-three-ways"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Triple Threat: Breaking Teltonika Routers Three Ways

**Provenance.** Original joint Claroty/OTORIO research, found through Teltonika vulnerability searches. Read executive findings, cloud enrollment mechanism, attack scenarios, summary and CVE descriptions.

**Who is behind it.** Researchers at two OT-security vendors. Demonstrated laboratory attacks; commercial incentives and selected products, rather than representative deployment sampling.

## Facts

- Researchers report "eight vulnerabilities" in RUT routers and RMS (Executive Summary). As of May 15, 2023; original disclosure, not eight compromised deployments. ^f1
- The unregistered-device path depends on "RMS management feature" being enabled by default and still enabled; identifiers can allow enrollment and remote commands (Takeover: Unregistered device over the cloud; CVE-2023-2586). Original test; same date. ^f2
- Authors thank Teltonika for "fixing all the reported issues" (Executive Summary). This establishes vendor remediation, not installed-fix coverage. Same date. ^f3

## Views

- Authors argue gateways can give access to internal IoT/industrial devices through internet services or the management cloud (Attack Vectors; Summary). Demonstrated paths, no quantified fleet risk. ^v1

## Summary

RUT241/RUT955 testing covers direct services, device enrollment, account takeover and cloud infrastructure. Removing public management exposure does not by itself remove cloud-management dependencies.

## Key numbers

Eight issues (executive); no reproducible exact exposure total or repair fraction.

## Methods and limits

Selected hardware/cloud tests. The article's thousands-exposed phrasing is not a dated census; worldwide installed-device claims are a different population. No production-router compromise or longitudinal installation study is demonstrated.
