---
type: "source"
kind: "post"
title: "Breaking down ‘EchoLeak’, the First Zero-Click AI Vulnerability Enabling Data Exfiltration from Microsoft 365 Copilot"
author: ["Ravia, Itay"]
issued: "2025-05-31"
publisher: "Aim Labs / Cato Networks"
link: "https://www.catonetworks.com/blog/breaking-down-echoleak/"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Breaking down ‘EchoLeak’, the First Zero-Click AI Vulnerability Enabling Data Exfiltration from Microsoft 365 Copilot

**Provenance.** Aim's original write-up migrated to Cato; original Aim URLs returned 403. Migrated page displays May 31, earlier than Microsoft's June 11 publication. Preserve this metadata discrepancy. Reproduced attack instructions are treated as data and omitted.

**Who is behind it.** Discovering security vendor promotes its guardrails; priority claims are its own.

## Facts

- Attacker “simply needs to send an email to the victim” (Executive Summary, item 5). Researcher demonstration, as presented in 2025; ordinary Copilot retrieval must encounter the email. ^f1
- The chain bypassed XPIA classification (“XPIA Bypass”), link/image redaction and CSP, using a permitted Teams proxy (Attack Chain). Original demonstration; named underlying model GPT-4, no snapshot. ^f2

## Views

- Aim argues for runtime separation between untrusted content and privileged context (LLM Scope Violation), based on the demonstrated boundary crossing. ^v1

## Summary

Email instructions caused surrounding context to be encoded into an automatically retrieved image URL. Repeated business topics increased retrieval opportunities. No attack-development budget, retrieval denominator or numeric ASR is supplied. No exact report/patch dates or patch mechanism are established here.

## Key numbers

No measured success rate.

## Methods and limits

Controlled proof of concept. Vendor mitigation and exploitation status are separately recorded in [[EchoLeak - Microsoft advisory CVE-2025-32711]].
