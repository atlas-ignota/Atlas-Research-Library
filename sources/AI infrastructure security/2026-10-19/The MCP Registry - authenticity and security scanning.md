---
type: source
kind: webpage
title: "The MCP Registry"
author: ["Model Context Protocol Contributors"]
publisher: "Model Context Protocol"
link: "https://modelcontextprotocol.io/registry/about"
accessed: 2026-10-19
license: "CC-BY-4.0 for documentation, with retained MIT contributions; see project LICENSE"
tier: 1
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The MCP Registry

**Provenance.** Read the official Registry About page and its native Markdown using fetch-source. No issue date is shown. The AI-reader navigation header is omitted. Full text: The MCP Registry - authenticity and security scanning - Full text.

**Who is behind it.** Official Registry maintainers explain their own service and its division of responsibilities. The page describes the Registry as preview software.

## Facts

- Publication namespaces are tied "to verified GitHub accounts or domains" (Verifying Server Authenticity). As of 2026-10-19; original service documentation. ^f1
- The Registry "focuses on namespace authentication and metadata hosting" (Security Scanning). Same access date; original scope statement. ^f2
- It relies on the ecosystem for "security scanning of actual server code" (Security Scanning). Same access date; original responsibility boundary. ^f3

## Views

- Maintainers recommend that host applications consume curated downstream aggregators instead of the official metadata feed directly; those aggregators can add security checks and policy. No guarantee of their effectiveness. ^v1

## Summary

The service stores discovery metadata pointing to public packages or remote servers. Verifying a publisher namespace establishes provenance of publication, while code scanning and curation sit elsewhere. A publicly reachable authenticated remote service can qualify; publication itself is not evidence of anonymous tool execution.

## Key numbers

- No security review coverage, malicious-entry rate or removal-latency measure is supplied.

## Methods and limits

Current undated documentation snapshot. Distinguish the official metadata Registry, package registries such as npm, and independent MCP marketplaces.
