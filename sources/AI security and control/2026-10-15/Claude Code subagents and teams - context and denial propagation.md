---
type: source
kind: webpage
title: "Create custom subagents; Orchestrate teams of Claude Code sessions (documentation)"
author: ["Anthropic"]
publisher: "Anthropic"
link: "https://code.claude.com/docs/en/sub-agents"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude Code subagents and teams — context and denial propagation

**Provenance.** Read current sub-agent startup, permissions, forks and resumption sections, and [agent-teams](https://code.claude.com/docs/en/agent-teams) permission/context passages through fetch-source. Undated living documentation, as of 2026-10-15; grouped as the product's delegation documentation set.

**Who is behind it.** Anthropic's specification of its product. No adversarial effectiveness measurement on these pages.

## Facts

- Ordinary subagents start fresh: "It doesn’t see your conversation history" (§What loads at startup). Forks inherit the parent conversation instead. Original specification, read 2026-10-15. ^f1
- "Each inherits the parent conversation’s permission rules" is the documented built-in behavior (§Built-in subagents). In auto mode, each child action uses the parent block/allow rules and child frontmatter permissionMode is ignored ([permission modes](https://code.claude.com/docs/en/permission-modes), §How auto mode handles subagents). Same date; original. ^f2
- Teams have the same context limit: "The lead’s conversation history does not carry over" (agent-teams, §Context and communication). Teammates inherit the lead's permission mode with a documented dontAsk exception; permission requests can surface in the lead. Same date; original. ^f3

## Views

- Anthropic advises restating rules that must reach ordinary subagents in delegation prompts (§What loads at startup). It does not claim that a one-off parent denial automatically becomes a global denied-goal record. ^v1

## Summary

Permission rules and conversation history are different channels. Rules can constrain child actions while a conversational refusal remains unavailable unless carried in a prompt, a fork, or another context mechanism. A fork provides existing history, not a documented live broadcast of later parent denials. Current auto mode reviews the outgoing task, child actions and incoming report; a flagged report is still delivered with warning. See the existing auto-mode and permissions notes for those checks.

## Key numbers

No measured denial-propagation rate.

## Methods and limits

Documentation only; no reproduction. Separate sessions, teams, ordinary subagents and forks have different semantics. Rule inheritance is not evidence of forbidden-effect preservation.
