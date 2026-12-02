---
type: source
kind: webpage
title: "Charlotte AI: Agentic Analyst for Cybersecurity"
author: ["CrowdStrike"]
publisher: "CrowdStrike"
link: "https://www.crowdstrike.com/en-us/platform/charlotte-ai/"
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

# Charlotte AI: Agentic Analyst for Cybersecurity

**Provenance.** Current product page and FAQ read October 19, 2026, including all approval and rollback answers. No publication/update date shown.

**Who is behind it.** Vendor product marketing with specific FAQ claims; no implementation audit or independent validation of control enforcement.

## Facts

- The FAQ states "Charlotte AI does not take automated response actions by default." Teams configure autonomous versus approval-gated actions through Agentic SOAR or AgentWorks (Can Charlotte AI take response actions...). Original vendor claim as read October 19, 2026. ^f1
- Prebuilt agents initially supply information/recommendations. Environmental changes require "explicit configuration and approval" by an authorized team member (Can I control which agents...). This is authorization to configure autonomy, not necessarily approval of every subsequent action. Original specification as read October 19, 2026. ^f2
- The guardrail list includes "agent version history and rollback" (What guardrails...). It names agent-version rollback, not reversal of completed endpoint, identity or file changes. Original wording; the latter distinction is this reader's interpretation. Original specification as read October 19, 2026. ^f3

## Views

- CrowdStrike presents role permissions, traces, spending caps and configurable approval as safe, auditable deployment controls; effectiveness is not demonstrated here. ^v1

## Summary

The page permits configured unattended response while saying that default prebuilt agents do not modify the environment. The listed controls describe governance and observability, but give no operational cancellation or action-undo workflow. Version rollback should not be read as restoring an already-changed production system.

## Methods and limits

Marketing FAQ snapshot. More concrete runtime limits: [[CrowdStrike AgentWorks MCP - timeout and approval limits]].
