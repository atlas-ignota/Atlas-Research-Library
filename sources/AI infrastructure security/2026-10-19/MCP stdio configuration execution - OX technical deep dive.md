---
type: source
kind: post
title: "The Mother of All AI Supply Chains: Technical Deep Dive"
author: ["Bustan, Moshe Siman Tov", "Naamnih, Mustafa", "Zadok, Nir"]
issued: 2026-04-15
publisher: "OX Security"
link: "https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Mother of All AI Supply Chains: Technical Deep Dive

**Provenance.** Read the original companion to [[MCP registry trial balloons and configuration execution - OX April 2026]], particularly the concrete configuration-to-process paths and named case studies. Older route without `/blog/` redirects here. No executable payload copied.

**Who is behind it.** OX application-security researchers describe their own demonstrations. They advocate an SDK architecture change; their provider-response account is not independently corroborated here.

## Facts

- OX demonstrates attacker-controlled command configuration reaching process launch, dangerous "when combined with user input" (Root Vulnerability). As of 2026-04-15; original demonstration, distinct from a malicious description read by a model. ^f1
- In its Letta test, researchers "replaced the streamable-http configuration" with a stdio configuration (LettaAI case study). Same date; original authenticated production demonstration, not evidence of hostile exploitation. ^f2
- Its Windsurf chain starts when a victim "copies a prompt that appears legitimate" before agent-mediated configuration edits execute a local command (Windsurf case study). Same date; original demonstration associated with CVE-2026-30615. Its later no-further-interaction step should not erase that prerequisite. ^f3

## Views

- OX recommends selecting executable commands from a predefined list or explicitly marking unsafe configuration. The examples establish unsafe application trust boundaries; its broader claim that intended stdio launching is itself a protocol vulnerability is an assessment. No fixed releases are identified for these case studies on this page. ^v1
