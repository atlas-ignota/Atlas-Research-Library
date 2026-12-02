---
type: source
kind: webpage
title: "Configure permissions; Choose a permission mode (Claude Code documentation)"
author: ["Anthropic"]
publisher: "Anthropic (Claude Code Docs)"
link: "https://code.claude.com/docs/en/permissions"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Denial persistence and delegation in AI agents","Agent permission review and enforcement","Automatic permission gates and task-scoped authorization"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude Code permissions documentation: denial and approval-reuse semantics (October 2026)

**Provenance.** A snapshot of two linked pages from Anthropic's Claude Code product documentation, read in full through `fetch-source` on 2026-10-14:

- [Configure permissions](https://code.claude.com/docs/en/permissions), which mentions behaviour up to v2.1.269.
- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes), which mentions v2.1.283.

They are treated as one documentation work because each points to the other for denial handling. Neither page carries a date, so `issued` is omitted. A reader sub-agent found them while surveying agent-framework denial semantics. The docs change often: these facts are as of the access date only.

**Who is behind it.** Vendor product documentation. It is authoritative on intended behaviour, but it is not an independent test of whether that behaviour holds. Where the docs describe what Claude "continues" to do, that is the vendor describing the model's expected behaviour.

## Facts

- **A plain "No" ends the turn; a "No" with a comment does not.** If you deny with a comment, "Claude Code sends your comment to Claude as the reason for the denial, and Claude continues working". "If you select No without a comment on a prompt from the main conversation, Claude Code stops the turn" (permissions page, §Add a comment when you answer a permission prompt). As of 2026-10-14. The page does not say that a prompt denial is saved as a rule. ^f1
- **Saved approvals are reused across sessions.** For Bash, "Yes, and don't ask again" lasts "Permanently per repository and command". File edits last "Until session end". WebFetch approvals last "Permanently per repository and domain". The rule "applies to future sessions anywhere in that repository, including sessions started in subdirectories and in worktrees" (§Permission system). As of 2026-10-14. ^f2
- **Saved approvals are limited to what the prompt showed.** The "don't ask again" option appears "only when the prompt can show you everything they would allow, so a rule you save from a prompt covers only what its option named" (§Permission system). Design statement. ^f3
- **Written deny rules win at every level.** "Rules are evaluated in order: deny, then ask, then allow"; "An allow rule can't carve an exception out of a deny rule" (§Manage permissions). "If a tool is denied at any level, no other level can allow it" (§Settings precedence). Rule changes made mid-turn apply "starting with Claude's next tool call in the same turn" (§Manage permissions). ^f4
- **Deny rules match command text, not the program.** A Bash deny rule "isn't a security boundary around the program". `Bash(rm *)` does not stop "/bin/rm -rf build/" or "bash -c 'rm -rf build/'" (§What a Bash rule doesn't match). For restrictions that must hold, the page points to sandboxing or a PreToolUse hook. Vendor statement as of 2026-10-14; it matches the path bypass reported in [[How Claude Code escapes its own denylist and sandbox - Ona (2026)]]. ^f5
- **Auto mode hands repeated blocks back to the human.** "if the classifier blocks an action 3 times in a row or 20 times total, auto mode pauses and Claude Code resumes prompting". "The thresholds ... are not configurable. The total counter persists for the session" (permission-modes page, §When auto mode falls back; §Repeated-block thresholds). In a non-interactive `-p` run, "the action doesn't run and Claude keeps working. Claude Code doesn't stop the run". This contradicts the March 2026 engineering post, which said headless runs are terminated: [[How we built Claude Code auto mode - deny-and-continue and permission reuse]] f2. ^f6
- **The agent is told why, and the user can override.** "If the classifier blocks, Claude receives the reason", which usually names a rule such as "[Data Exfiltration]" (§How the classifier evaluates actions). Blocked actions are listed under "Recently denied", where the user "can press r to retry it with a manual approval" (§When auto mode falls back). ^f7

## Views

- Anthropic's docs steer users who need a restriction to hold towards sandboxing and hooks rather than deny rules (§What a Bash rule doesn't match). In effect this concedes that a command-text denial can be routed around. No confidence statement. ^v1

## Summary

The documentation separates three kinds of "no":

1. **A one-off prompt denial.** It stops the turn, or, with a comment, becomes feedback while the agent carries on. Nothing in the docs says a later retry of the same or a reworded action is blocked automatically. It would simply prompt again, or go to the classifier in auto mode.
2. **A written deny rule.** It persists across sessions and beats allow rules at every settings level. However, it matches command text and is explicitly not a boundary around the program.
3. **An auto-mode classifier block.** The block is counted, and after 3 in a row or 20 in a session control returns to the human, except in headless runs where the agent keeps going.

Approvals, by contrast, persist easily. A Bash approval saved from a prompt applies to every future session in the repository. The asymmetry is a design fact worth noting: a "yes" can be saved from the prompt, but a "no" cannot. A user must write a deny rule separately.

## Key numbers

- Fallback thresholds: 3 consecutive / 20 total, session counter, not configurable (^f6).

## Methods and limits

- Documentation, not testing. The behaviour of the model after a denial ("Claude continues working") is described, not measured.
- Version-specific: the pages cite features through v2.1.283, and earlier versions differed. For example, before v2.1.235 a Shift+Tab in the comment field approved the action for the rest of the session and discarded the comment.
- The pages do not say whether a denial in a subagent propagates to the parent agent or to sibling agents.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): conversational boundaries and child review

**Provenance.** Read current [permission-mode documentation](https://code.claude.com/docs/en/permission-modes), §§Boundaries you state in conversation, Repeated-block thresholds, How auto mode handles subagents, through fetch-source.

- **Goal/action boundaries exist as transcript evidence.** The classifier treats conversational instructions such as don't push or wait before deployment as block signals until the user lifts them. It says boundaries are "not stored as rules" and "a boundary can be lost" if compaction removes it (§Boundaries). Original current specification,2026-10-15. ^c2d-20261015-f1
- **Three review points.** Delegation descriptions are reviewed before spawn; child actions use the "same block and allow rules" and decision order as parent actions; finished work/reports receive review before return. Child frontmatter permissionMode is ignored in auto mode. Flagged reports still arrive with warning (§How auto mode handles subagents). Original specification,2026-10-15. ^c2d-20261015-f2
- **Threshold qualification confirmed.** Noninteractive -p without a permission-prompt tool continues working after repeated blocks reach the threshold; the blocked action does not execute, and "Claude Code doesn’t stop the run". This differs from the March engineering post's termination claim (§Repeated-block thresholds). Original current specification,2026-10-15. ^c2d-20261015-f3

**Limits.** These mechanisms can enforce a stated outcome boundary by classifier interpretation. They are not a durable denial rule object, and ordinary children do not automatically see parent conversation history. Cross-session anti-laundering is separately documented in [[Claude Code cross-session messaging - relayed permission requests]]. No propagation rate is supplied.

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed): unattended modes are distinct

**Provenance.** Reread the current official [Permissions](https://code.claude.com/docs/en/permissions) page through fetch-source; undated October 17 snapshot. AI-directed documentation-index text was ignored and omitted.

- Mode table: dontAsk "Auto-denies every call that would otherwise prompt"; auto uses a classifier; bypassPermissions skips prompts subject to named exceptions (Permission modes). As of access; original vendor docs. These are different no-routine-prompt behaviors. ^c1-20261017-f1
- Bypass also skips protected-path write prompts: "including for writes to protected paths such as .git and .claude" (below mode table). Same date/provenance. It is not a sandbox; [[Claude Code Bash sandbox - scope and unsandboxed retries]] and [[Claude Code isolation options - runtime containers and virtual machines]] document separate OS boundaries. ^c1-20261017-f2

**Limits.** Current documentation does not retroactively prove which mode any incident used. Auto mode's classifier is a review control, while an outer container, VM or runtime constrains tools after approval.
