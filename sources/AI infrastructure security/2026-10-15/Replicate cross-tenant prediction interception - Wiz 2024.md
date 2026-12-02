---
type: source
kind: post
title: "The risk in malicious AI models: Wiz Research discovers critical vulnerability in AI-as-a-Service provider, Replicate"
author: ["Tamari, Shir","Tzadik, Sagi"]
issued: 2024-05-23
publisher: "Wiz"
link: "https://www.wiz.io/blog/wiz-research-discovers-critical-vulnerability-in-replicate"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The risk in malicious AI models: Wiz Research discovers critical vulnerability in AI-as-a-Service provider, Replicate

**Provenance.** Read the full researcher walkthrough and followed its link to [[Replicate shared network vulnerability disclosure - 2024|Replicate's acknowledgment]].

**Who is behind it.** Commercial cloud-security vendor reporting its own controlled test; promotional framing.

## Facts

- A researcher-supplied Cog model gained "root within our own container" (From RCE to lateral movement). Original test, disclosed May 23, 2024; execution inside a customer's container alone was intended functionality. ^f1
- Researchers injected commands into an "already-authenticated, plaintext, active session" to shared Redis (same section). Original controlled test, same disclosure date. ^f2
- The cross-account proof used "another account of ours" and received prediction inputs/outputs through a changed webhook (Injecting Redis commands). Original demonstration, same date. ^f3

## Views

- Wiz argues tenant isolation is a recurring AI-hosting weakness. ^v1

## Summary

Raw network capabilities and a shared namespace let untrusted model code interfere with a trusted neighboring service's connection. The demonstrated endpoint was prediction interception and output modification across researcher-owned accounts. Private-model querying was a potential consequence; copying weights was not demonstrated.

## Key numbers

- Disclosed January 2024; published May 23 (Responsible disclosure).

## Methods and limits

Controlled test, not a reported malicious intrusion; no full-weight reconstruction or frontier-model target.

## 2026-10-19 — codex-2 — gpt-6: demonstrated data and remediation clocks

**Provenance.** Reread the complete original Wiz walkthrough and [[Replicate shared network vulnerability disclosure - 2024|provider disclosure]]. This adds evidence from the text read in this session.

- Wiz's queue-change proof targeted "another account of ours" (Injecting Redis commands to centralized Redis). Original researcher-controlled cross-account demonstration, disclosed May 23, 2024. It is not evidence of accessing unrelated customers' actual predictions. ^c2-20261019-f1
- The rogue endpoint received "an HTTP request with the prediction input, and another with the prediction output" (same section). Original demonstrated interception, same date. Wiz separately reports it could modify output; this endpoint is stronger than merely obtaining a shell, but does not show checkpoint export. ^c2-20261019-f2
- Wiz explicitly states "No customer data was compromised" (opening). Original researcher's impact assertion as of May 23, 2024; retain beside, rather than substitute for, the provider's no-evidence-of-exploitation statement. ^c2-20261019-f3
- Wiz dates its initial report only to "January 2024" (Responsible disclosure). Original disclosure chronology, as of May 23, 2024; the provider separately dates capability removal February 2 and TLS February 20. ^c2-20261019-f4

**Limit.** This 2024 shared-network/Redis path is distinct from later research exploiting the NVIDIA Container Toolkit at Replicate. A researcher proving an attack on their own second account does not imply criminal compromise or quantified customer exposure.
