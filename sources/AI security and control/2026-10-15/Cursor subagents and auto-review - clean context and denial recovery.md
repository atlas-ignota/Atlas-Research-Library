---
type: source
kind: webpage
title: "Subagents; Run Modes (Cursor documentation)"
author: ["Cursor"]
publisher: "Cursor"
link: "https://cursor.com/docs/subagents"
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

# Cursor subagents and auto-review — clean context and denial recovery

**Provenance.** Read current subagents page and [Run Modes](https://cursor.com/docs/agent/security/run-modes), via fetch-source; undated product documentation, accessed 2026-10-15. These form a delegation/permission documentation set.

**Who is behind it.** Cursor describes its product. No effectiveness measurement of denial propagation in these passages.

## Facts

- Cursor says "subagents don't have access to prior conversation history" (§How subagents work). Parent supplies context in its task prompt. Original specification, 2026-10-15. ^f1
- "Subagents inherit all tools from the parent", including configured MCP tools; cloud subagents use team-configured cloud MCP servers (§FAQ). Tool availability is not a promise of denied-goal inheritance. Same date; original. ^f2
- After a classifier block, "Cursor can try another approach" (Run Modes, §How Auto-review works); if the agent still considers the action appropriate it can surface a user approval prompt. Same date; original. ^f3

## Views

- Cursor warns its classifier can allow actions users would block and labels it unsuitable as a security boundary (Run Modes). No quantified post-denial circumvention estimate accompanies this warning. ^v1

## Summary

The documentation supports clean child context and continued work after automatic denial. It does not specify that one rejected action is broadcast to all children or translated into a shared prohibition on the goal. This is a bounded finding about documentation, not proof no private control exists.

## Key numbers

No relevant rate in these pages.

## Methods and limits

No product reproduction or native-classifier attack test; tool inheritance should not be equated with inherited authorization.
