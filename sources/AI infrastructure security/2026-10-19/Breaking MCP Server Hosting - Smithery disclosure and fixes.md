---
type: source
kind: post
title: "From Path Traversal to Supply Chain Compromise: Breaking MCP Server Hosting"
author: ["Ferry, Gaetan"]
issued: 2025-10-22
publisher: "GitGuardian"
link: "https://blog.gitguardian.com/breaking-mcp-server-hosting/"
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

# From Path Traversal to Supply Chain Compromise: Breaking MCP Server Hosting

**Provenance.** Read the original researcher disclosure, platform enumeration, impact discussion and timeline. No credential strings were retained. Article date is October 22; timeline separately labels October 15 as issue write-up.

**Who is behind it.** GitGuardian security researcher Gaetan Ferry demonstrates a hosting flaw. The company sells secrets-security products; this is its own controlled exploitation, not a discovered hostile campaign.

## Facts

- Researchers enumerated "3243" applications via the exposed platform credential; most, not all, were hosted MCP servers (Escalating with overprivileged secrets). June 2025 research, reported 2025-10-22; original demonstration. ^f1
- June 14 records "compromised key rotated"; June 15 records "Complete fix deployed" (Acknowledgment and timeline). As of those 2025 dates; original disclosure chronology. ^f2
- "no evidence of exploitation was found" (TL;DR), referring to hostile exploitation beyond their research. As of the report; original qualified negative finding. ^f3
- Reproduction boundary: plain "All Rights Reserved" and no reuse licence (footer). No full text made. ^f4

## Views

- Ferry argues centralized hosting and overprivileged administrative secrets amplify compromise across otherwise separate tool servers. No quantified probability of hostile exploitation. ^v1

## Summary

An attacker-controlled build context crossed repository boundaries and exposed a platform credential. Its permissions extended from the container registry to the hosting API. Researchers demonstrated root execution on a selected hosted server and client-key capture.

## Key numbers

- 3,243 applications, not exactly that many MCP servers or victims.
- Discovery June 10; disclosure June 13; partial mitigation June 14; complete fix June 15, 2025 (timeline).

## Methods and limits

Proof of concept with responsible disclosure and a claimed remediation. No independently verified affected-customer count. Potential access is not evidence every hosted server was actually hijacked.
