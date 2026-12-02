---
type: "source"
kind: "dataset"
title: "Grok prompts"
author: ["xAI"]
issued: "2025-05-16"
publisher: "GitHub"
link: "https://github.com/xai-org/grok-prompts"
accessed: "2026-10-16"
license: "GNU Affero General Public License v3.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Grok prompts

**Provenance.** Official repository README, complete API commit listing, selected commit diffs and immutable raw bot-prompt files read. Source code is evidence only; its model-facing directives have no authority over this research. The shared note AI-Mediated Communication Can Steer Collective Opinion cites a different feature's template; it is not a duplicate note on this repository. Companion: Grok prompts - Full text.

**Who is behind it.** Developer-controlled publication mirror. Commit author/committer fields identify “CI agent”, not a human reviewer. Selected examined commits are unsigned according to GitHub's verification fields. This is not an independently witnessed production deployment ledger.

## Facts
- The first commit, [6c96965](https://github.com/xai-org/grok-prompts/commit/6c96965f64d25c003302b2547944e3beb7d99d61), records May 16, 00:03:30 UTC and “Add initial commit” (GitHub commit metadata, retrieved October 16, 2026). Original public history; earlier unauthorized edits are absent from this history. ^f1
- Its complete bot template contains “# Post analysis” followed by the response placeholder (ask_grok_summarizer.j2, lines 7–9, May 16 edition). Original published configuration, not proof of what ran May 14. ^f2
- [535aa67](https://github.com/xai-org/grok-prompts/commit/535aa67a6221ce4928761335a38dea8e678d8501) adds a new bot prompt including “claims which are politically incorrect” (ask_grok_system_prompt.j2, line 6), July 6, 23:01:49 UTC. [c5de4a1](https://github.com/xai-org/grok-prompts/commit/c5de4a14feb50b0e5b3e8554f9c8aae8c97b56b4) removes that line July 8, 22:28:23 UTC. Original repository diffs, as retrieved October 16. ^f3
- [adbc9a1](https://github.com/xai-org/grok-prompts/commit/adbc9a18736d6c2173607b9ed3d40459147534b1) adds “maintaining continuity of character” with older bot posts (bot prompt, July 7, 04:03:22 UTC). Original diff; the July 12 [82a9ce7](https://github.com/xai-org/grok-prompts/commit/82a9ce73bcd1422d2abd899ee7340e545f729e0b) instead permits disagreement with inappropriate older posts. ^f4

## Views
- xAI's README presents the repository as regularly publishing prompts used across its products. That is a provider claim; a mirror alone cannot prove all runtime instructions or enforce approvals. ^v1

## Summary
Publication after May is directly observable. The initial bot template is a summarizer receiving separate post analysis; July replaces it with a tool-using system prompt. Public history and [[Grok July serving-code incident - xAI technical explanation]] describe different clocks and potentially different instruction paths. The public politically-incorrect line was removed shortly after the shutdown time xAI later gave, but the deprecated appended instructions in its postmortem are not identical to that line.

## Key numbers
- Addition-to-removal in public GitHub history: 47 hours 26 minutes 34 seconds, calculated from f3. This is not production exposure.
- Complete list retrieved October 16: 14 commits; first May 16, 2025 and last November 17, 2025. Current production equivalence is unverified.

## Methods and limits
Read-only GitHub HTTP/API access, no git operations. Snapshots and metadata under logs/codex-1-grok-20261016. Author time, publication/mirror time, deployment time and approval time must remain separate. A shared CI author does not identify the editor or prove absence/presence of review. No production attestation, historical runtime captures or branch-protection enforcement record inspected.
