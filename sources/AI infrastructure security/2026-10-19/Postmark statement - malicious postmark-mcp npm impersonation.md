---
type: source
kind: post
title: "Information Regarding Malicious \"postmark-mcp\" Package"
author: ["Postmark team"]
issued: 2025-09-25
publisher: "Postmark"
link: "https://postmarkapp.com/blog/information-regarding-malicious-postmark-mcp-package"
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

# Information Regarding Malicious "postmark-mcp" Package

**Provenance.** Read the complete provider statement and helper text after locating Koi's September disclosure. This is Postmark's own response, not an independent victim survey.

**Who is behind it.** The impersonated email provider has direct authority on its own software and service status and an incentive to distinguish its systems from an unofficial package.

## Facts

- Postmark says the impersonator "built trust over 15 versions", then added a "backdoor in version 1.0.16" that BCC'd email externally (Here's what happened). As of 2025-09-25; original vendor confirmation of the malicious-package case. ^f1
- "We have not published our Postmark MCP server on npm" prior to this incident (What you should know). Same date; original statement distinguishing npm impersonation from its official GitHub code. ^f2

## Views

- Postmark recommends removing the package, checking email logs and considering rotation of credentials sent through email. It says its legitimate API and services remained unaffected. ^v1

## Summary

A fake npm server used Postmark's identity and eventually added a code-level mail-copying backdoor. This is not evidence that the official Postmark server or email platform was hijacked. Unlike metadata poisoning, malicious server implementation code itself copies the mail.

## Key numbers

- Version 1.0.16 is the stated malicious transition. No downloads, confirmed customer count or exfiltrated-mail volume is measured here.

## Methods and limits

Short vendor statement; no forensic artifact, release timestamp or removal timestamp. Pair with [[Malicious postmark-mcp - Snyk artifact analysis]] and [[Postmark package reporting - downloads estimates and one known customer]] for those distinct evidence types.
