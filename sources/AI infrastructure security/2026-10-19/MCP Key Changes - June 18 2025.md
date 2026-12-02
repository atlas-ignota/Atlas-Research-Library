---
type: source
kind: standard
title: "Key Changes"
author: ["Model Context Protocol Contributors"]
issued: 2025-06-18
publisher: "Model Context Protocol"
link: "https://modelcontextprotocol.io/specification/2025-06-18/changelog"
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

# Key Changes

**Provenance.** Read the dated official changelog using fetch-source, following authorization-history searches. Its documentation navigation instruction aimed at AI readers is omitted.

**Who is behind it.** Protocol contributors record specification changes. Release requirements are authoritative for design intent, not proof that deployed software was upgraded.

## Facts

- June classifies MCP servers as "OAuth Resource Servers" (Major changes). As of 2025-06-18; original change record. ^f1
- It requires client Resource Indicators under RFC 8707 "to prevent malicious servers from obtaining access tokens" (Major changes). Same date; original normative-change statement. ^f2

## Views

- Maintainers present resource-specific authorization and protected-resource metadata as security and interoperability improvements; no empirical effectiveness claim accompanies the change. ^v1

## Summary

June separates the resource-server and authorization-server roles and adds protected-resource discovery and resource indicators. This gives a dated anchor for the token-binding change rather than projecting current requirements back onto early clients.

## Key numbers

- RFC 8707 is a standards identifier, not a measured result.

## Methods and limits

Changelog reading. The entry records what changed from March; it does not establish a patch rollout date or fix metadata prompt injection.
