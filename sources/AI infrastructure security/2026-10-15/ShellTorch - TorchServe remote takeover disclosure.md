---
type: source
kind: post
title: "ShellTorch: Multiple Critical Vulnerabilities in PyTorch TorchServe Threatens Countless AI Users"
author: ["Levcovich, Idan","Elbaz, Gal","Kaplan, Guy"]
issued: 2023-10-03
publisher: "Oligo Security"
link: "https://www.oligo.security/blog/shelltorch-torchserve-ssrf-vulnerability-cve-2023-43654"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ShellTorch: Multiple Critical Vulnerabilities in PyTorch TorchServe Threatens Countless AI Users

**Provenance.** Read the original disclosure's attack summary, scope, mitigation and timeline via fetch-source.

**Who is behind it.** Discovering runtime-security vendor; exposure estimates and impact language are promotional, without a public sample audit here.

## Facts

- Oligo describes an exposed management interface "without any form of authentication", SSRF and unsafe model deserialization leading to RCE (Executive Summary). Original research disclosure, October 3, 2023. ^f1
- Version 0.8.2 "only adds a warning" for the SSRF issue; configuration changes were also needed (Mitigation). Original patch qualification, same date. ^f2
- It distinguishes managed services' "compensating controls that reduce the exposure" from vulnerable self-managed deep-learning containers (Introduction). Original scope qualification, same date. ^f3

## Views

- Oligo recommends restricting management access and permitted model sources. ^v1

## Summary

The chain turns a serving management feature into attacker-controlled code execution. It establishes a plausible route toward locally readable weights, conditional on deployment permissions. The article reports vulnerable instances, rather than verified theft from those instances.

## Key numbers

- Historical scope: TorchServe 0.8.1 and earlier; 0.8.2 warning (Executive Summary; Fact 2).

## Methods and limits

Research disclosure and exposure scan; no measured checkpoint export or malicious campaign demonstrated.
