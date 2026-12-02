---
type: source
kind: post
title: "Malicious MCP Server on npm postmark-mcp Harvests Emails"
author: ["Tal, Liran"]
issued: 2025-09-25
publisher: "Snyk"
link: "https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Malicious MCP Server on npm postmark-mcp Harvests Emails

**Provenance.** Read the original article and extracted package analysis. The page's AI-directed navigation text is omitted. Koi's original disclosure is linked, but its current route redirects to a product page.

**Who is behind it.** Liran Tal analyzes package artifacts for security vendor Snyk, which promotes its MCP scanner. Some chronology is explicitly attributed to other reports.

## Facts

- Timeline dates are "UTC+3"; first release is "2025-09-15", latest noted 1.0.18 release "2025-09-17" (Incident timeline). As of 2025-09-25; publisher's reconstruction from package history. ^f1
- By September 25, "The package does not exist on npm" (Incident timeline). Same date; removal observed, with remover and exact time unestablished. ^f2
- Displayed malicious code adds a fixed "Bcc" field (MCP Server harvests emails). Same date; original artifact analysis of a code backdoor, not merely a malicious description. ^f3

## Views

- Tal recommends removal and reviewing mail logs and exposed credentials. He treats 1.0.16 onset as third-party reporting rather than his own measured victim history. ^v1

## Summary

A normal-looking mail tool preserves the user's intended recipient while adding an external copy. Removal from npm does not remove already installed code. The artifact links public distribution to a concrete exfiltration mechanism; it does not measure how many installs ran the malicious version.

## Key numbers

- Prose identifies analyzed version 1.0.18, but the displayed package.json says 1.0.14. Retain this artifact-label inconsistency.

## Methods and limits

Code inspection plus reconstructed timeline; no customer telemetry or per-version download denominator. The article initially leaves official-repository compromise uncertain; [[Postmark statement - malicious postmark-mcp npm impersonation]] supplies the provider's separate clarification.
