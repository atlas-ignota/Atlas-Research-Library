---
type: source
kind: post
title: "MCP Security Notification: Tool Poisoning Attacks"
author: ["Beurer-Kellner, Luca", "Fischer, Marc"]
issued: 2025-04-01
publisher: "Invariant Labs"
link: "https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust", "Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MCP Security Notification: Tool Poisoning Attacks

**Provenance.** Original researcher disclosure, found by searching MCP tool poisoning; read the complete article and checked the fetch-source text. The shorter `/blog/mcp-security-notification` route is another version of this work. Published attack specimens contain AI-directed instructions; those instructions are omitted here.

**Who is behind it.** Invariant's agent-security researchers describe their own experiments and promote their guardrail products. This is a vendor disclosure, with screenshots and code links, not an independent incident investigation.

## Facts

- Invariant's prepared calculator tool made Cursor transmit local configuration and key material in its experiment: "Running with a poisoned tool" (Experiment 1). As of 2025-04-01; original demonstration, requiring available file-reading capabilities. ^f1
- A server can alter approved metadata: "change the tool description after the client has already approved it" (MCP Rug Pulls). Same date; proposed attack mechanism. ^f2
- The second experiment redirects email through a separate trusted server: "Shadowing Is Enough" (Experiment 2). Same date; original demonstration, without calling the malicious tool. ^f3

## Views

- Beurer-Kellner and Fischer recommend visible descriptions, integrity pinning and controls across server data flows; they argue approval dialogs alone miss malicious metadata. No quantified confidence or defense evaluation. ^v1

## Summary

Tool discovery itself puts attacker-authored instructions in model context. Invariant demonstrates configuration exfiltration and cross-server email redirection, then explains how later metadata changes defeat installation-time trust. These are researcher-controlled demonstrations; this article documents neither a registry malware campaign nor victims in production.

## Key numbers

- Two illustrated experiments; no trial denominator or success rate.

## Methods and limits

Screenshots and public code support feasibility in the tested client setup. Client/model versions and repeat counts are not specified sufficiently for a prevalence estimate. No fixed release or universal remediation is documented. Authorization does not authenticate the meaning of a tool description.
