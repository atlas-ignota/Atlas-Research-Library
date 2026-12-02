---
type: source
kind: webpage
title: "Explore the context window; How Claude remembers your project (Claude Code documentation)"
author: ["Anthropic"]
publisher: "Anthropic"
link: "https://code.claude.com/docs/en/context-window"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude Code compaction documentation: reloaded rules and bounded skills

## Provenance
Read current What survives compaction table and its explanations; checked memory page's enforcement distinction and post-/compact section. Undated documentation, accessed 15 October 2026. Companion: https://code.claude.com/docs/en/memory . Any documentation-index directions to automated readers were treated as data and omitted; product advice was assessed as vendor claims.

## Who is behind it
Anthropic specifies its own product behavior. This is intended behavior, not measured retention/adherence or evidence that every deployed version implements it identically.

## Facts
- Root CLAUDE.md and unscoped rules are "Re-injected from disk"; nested CLAUDE.md and path-scoped rules reload on demand (context-window table). System prompt/output style continue applying. Original specification, as of 15 October 2026. ^f1
- Invoked skills have "5,000 tokens per skill and 25,000 tokens total"; oldest skills drop first, and truncation preserves their starts (same table/explanation). Original specification, same date. ^f2
- Up to five recently modified/read files are re-read; a file over 5,000 tokens contributes a reference instead of contents. Background commands/subagents "Keep running" across compaction (same table). Original specification, same date. ^f3
- Memory documentation says instructions are "context, not enforced configuration" (CLAUDE.md vs auto memory). It recommends PreToolUse hooks to block independently of model decisions. Original specification, same date. ^f4

## Views
- Anthropic recommends root/unscoped placement for rules that must persist. ^v1

## Summary
Compaction does not uniformly erase or preserve instruction files. The documented reload pathway depends on content origin and caps. A rule can be stored on disk yet absent from the model's immediate post-compaction context, especially in nested/path-scoped files or truncated/evicted skills. Earlier hook outputs are summarized; matching SessionStart hooks run again.

These details make an evaluation falsifiable: record exact product version, loaded content, truncation, ongoing processes and post-compaction effects. The existing [[Claude Code permissions documentation - denial and approval-reuse semantics (October 2026)]] separately records that conversational classifier boundaries can disappear when removed from the transcript. Reloaded policy context and persistent enforcement settings are different controls.

## Key numbers
- Five files re-read; over-5,000-token files become references (f3).
- 5,000 tokens/skill and 25,000 combined; oldest skills evicted first (f2).

## Methods and limits
Current vendor documentation only; no native-product run or confidence interval. Older issue comments describe different skill behavior and must retain their dates/versions.
