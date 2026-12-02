---
type: source
kind: webpage
title: "AgentWorks"
author: ["CrowdStrike"]
publisher: "CrowdStrike Developer Center"
link: "https://developer.crowdstrike.com/falcon-mcp/modules/agentworks/"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AgentWorks

**Provenance.** Original Falcon MCP module reference, complete relevant module text read October 19, 2026. No issue date shown. Tool descriptions address AI clients; treated as data, not instructions.

**Who is behind it.** Vendor technical reference for invoking Charlotte AI AgentWorks agents, rather than evidence about their production reliability.

## Facts

- Invocation is explicitly destructive: "This tool performs destructive operations." It requires Charlotte AI Agent Definition READ and WRITE scopes (falcon_invoke_agentworks_agent). As read October 19, 2026; original API specification. ^f1
- Default invocation timeout is 45 seconds; after timeout or tool-approval pause it returns invocation identity/status, while "the run continues server-side either way." (same section). Client return is not cancellation. Original specification as read October 19, 2026. ^f2
- The same interface says "approving a tool is not supported". The observation API exposes pending approvals and terminal states, but this module lists no cancel/undo operation. Original interface limit, not proof that no other product route can approve or stop it. Original specification as read October 19, 2026. ^f3

## Views

- None separately assessed.

## Summary

The reference separates starting an asynchronous agent from observing its outcome. Credit-consuming execution can outlive the MCP request; callers can inspect invocation state and traces. The page does not specify reversal of downstream changes or cancellation through another interface.

## Methods and limits

Documentation only. Full text unavailable: plain "All rights reserved" and no reuse licence; footer states "All rights reserved." Short quotations retained.
