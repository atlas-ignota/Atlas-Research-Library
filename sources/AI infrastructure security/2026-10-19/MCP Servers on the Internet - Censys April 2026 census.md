---
type: source
kind: post
title: "MCP Servers on the Internet"
author: ["Ellzey, Mark"]
issued: 2026-05-27
publisher: "Censys"
link: "https://censys.com/blog/mcp-servers-on-the-internet/"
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

# MCP Servers on the Internet

**Provenance.** Read the census, collection method and conclusion from the original page and helper text. Publication date verified in the page and its datePublished metadata.

**Who is behind it.** Censys Principal Security Researcher Mark Ellzey uses the company's internet-scanning platform. The report promotes its exposure dataset.

## Facts

- Censys counted "12,520 Internet-accessible MCP services across 8,758 unique IP addresses" (Executive Summary), as of 2026-04-28; original scan, collection beginning April 24. ^f1
- Determining tool functionality would require invocation, "which we did not do" (Outro). Same scan; original statement of testing limits. ^f2

## Views

- Ellzey warns that advertised capabilities could expose sensitive operations and that deployment is outpacing operational controls. Advertised names and descriptions do not establish effective backend privileges. ^v1

## Summary

Unauthenticated discovery collected declared tools, resources, prompts and metadata from reachable endpoints. The service count differs from unique hosts. This is evidence of anonymously discoverable interfaces, not 12,520 verified unauthenticated data-access or command-execution paths.

## Key numbers

- Main scan date April 28, 2026; May 6 update says more than 21,000 entries, while inconsistently describing underlying report data as April 24. Do not combine those snapshots.

## Methods and limits

No tool calls were executed and no population-wide exposure fraction is available. The page incorrectly calls March 2025 the latest stable protocol in a 2026 report; current specification evidence should come from the protocol itself.
