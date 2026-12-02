---
type: source
kind: standard
title: "Authorization"
author: ["Model Context Protocol Contributors"]
issued: 2026-07-28
publisher: "Model Context Protocol"
link: "https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization"
accessed: 2026-10-19
license: "Apache-2.0 with retained MIT contributions; see project LICENSE"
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

# Authorization

**Provenance.** Read the July 28, 2026 authorization chapter and downloaded both rendered text and native Markdown with fetch-source. Earlier editions: [March 26, 2025](https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization), [June 18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization), [November 25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization). The documentation header contains navigation instructions aimed at AI readers; these are omitted. Full text: MCP Authorization - July 2026 and prior editions - Full text.

**Who is behind it.** Protocol maintainers define interoperable requirements. This is normative design rather than deployment telemetry; hosting the specification does not certify implementations.

## Facts

- "Authorization is OPTIONAL" (Protocol Requirements). As of 2026-07-28; original normative rule. HTTP implementations supporting authorization SHOULD follow this flow; stdio SHOULD instead obtain credentials from the environment. ^f1
- Resource indicators belong in "both authorization requests and token requests" (Resource Parameter Implementation). Same date; original mandatory client requirement. ^f2
- Servers must check tokens were "issued specifically for them as the intended audience" (Token Handling), accepting only their own resource tokens and prohibiting other token transit. Same date; original requirements against audience confusion and token passthrough. ^f3

## Views

- Maintainers use resource binding and issuer checks to limit malicious-server token capture and authorization-server confusion. These are specified safeguards, not measured prevention rates. ^v1

## Summary

The authorization chapter separates access to an MCP resource from the downstream systems its server may use. Discovery identifies the authorization server; PKCE, resource indicators, audience validation and issuer checks bind the flow. Dynamic client registration is deprecated in the July edition. Transport authorization does not screen a tool's code, descriptions or behavior.

## Key numbers

- Edition 2026-07-28. No deployment compliance rate or assurance latency is supplied.

## Methods and limits

Read the current chapter; earlier edition links establish version locations, not a line-by-line historical audit. Required behavior applies where authorization is implemented. It does not make all internet-facing MCP endpoints authenticated.
