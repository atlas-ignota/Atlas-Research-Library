---
type: source
kind: webpage
title: "Policy engine (Gemini CLI documentation)"
author: ["Google"]
issued: 2026-04-30
publisher: "Google (Gemini CLI documentation, geminicli.com)"
link: "https://geminicli.com/docs/reference/policy-engine/"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gemini CLI policy engine: deny rules and persistent approvals

**Provenance.** Reference page in Google's Gemini CLI documentation, footer "Last updated: Apr 30, 2026". Read through `fetch-source` on 2026-10-14. Found by a reader sub-agent surveying framework denial semantics.

**Who is behind it.** Vendor documentation for an open-source coding agent. It describes configuration, not tested behaviour.

## Facts

- **Three decisions; denied tools can be hidden from the model.** The decisions are allow, deny and ask_user. Under deny, "The tool call is blocked and is not executed". For global rules, denied tools "are completely excluded from the model's memory" (§Decisions). As of the 2026-04-30 page revision. ^f1
- **No prompt in headless runs means deny.** ask_user "is treated as deny" in non-interactive mode (same section). ^f2
- **Conflicts are settled by priority, not by deny-first.** "the rule with the highest priority wins". The priority is computed as `tier_base + (toml_priority / 1000)` across Default, Extension, Workspace, User and Admin tiers (§Priority system and tiers). Unlike Claude Code and Codex, there is no blanket rule that deny beats allow. ^f3
- **Persistent approvals reach upward through the modes.** "Allow for all future sessions" approvals "explicitly includes the current mode and all more permissive modes in the hierarchy ( plan < default < autoEdit < yolo )" (§Approval modes). ^f4
- **A custom deny message reaches the model.** `denyMessage` "is returned to the model and user, useful for explaining *why* it was denied" (§TOML rule schema). ^f5

## Views

- None stated beyond calling deny "the recommended way to exclude tools" (§Decisions). ^v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): subagent rejection paths

**Provenance.** Read current policy/subagent docs plus Google source. Executor and scheduler pinned to commit `06d329873703ddabe8a842d962342ac4ad779e83` (14 October2026); companion updater/agent-scheduler/steering files read from main in the same session. No product run.

- Rules without a subagent selector "apply universally to all agents" ([subagents](https://geminicli.com/docs/core/subagents/), policy rules section). Original current specification,2026-10-15. ^c2d-20261015-f1
- A user Cancel is a soft rejection in the local executor. The affected child receives "Please acknowledge this, rethink your strategy, and try a different approach." The code expressly leaves aborted false; Ctrl+C follows a different hard-abort branch ([executor](https://github.com/google-gemini/gemini-cli/blob/06d329873703ddabe8a842d962342ac4ad779e83/packages/core/src/agents/local-executor.ts#L1329)). Original source inspected,2026-10-15. ^c2d-20261015-f2
- The [scheduler](https://github.com/google-gemini/gemini-cli/blob/06d329873703ddabe8a842d962342ac4ad779e83/packages/core/src/scheduler/scheduler.ts#L756) records "User denied execution.", skips execution and normally cancels queued calls in that batch. Agent scheduling creates a scheduler for each subagent batch. The inspected policy updater publishes saved policy updates for Always Allow variants; its Cancel branch does not create a persistent denied-goal rule. Original source inspection, bounded to these paths. ^c2d-20261015-f3
- **A distinct human-steering channel exists.** The comment "Hints added AFTER this point" at executor lines638–661 describes subscribing active local agents to new user_steering injections. They capture the current index to avoid replaying old hints. The injection service gates this channel on steering being enabled. Thus a new correction can reach active children, but an approval Cancel is a separate path and newly spawned children do not replay all earlier steering through this mechanism. Original source inspection. ^c2d-20261015-f4

## Summary of this addition

Gemini's shared policy rules can constrain local children, and an individual refusal reaches the child whose call was rejected. That refusal deliberately allows rethinking. Batch cancellation is broader than a single call, narrower than proof all parallel agents stop. Ordinary human steering is broadcast when enabled, which is useful positive evidence but must not be conflated with a permission-denial event. No measured semantic denial-propagation or post-denial circumvention rate is provided.

## Key numbers from this addition

No effectiveness rate. Source pin is an implementation version, not a deployed release guarantee.

## Methods and limits of this addition

Read docs, separate-chat creation, soft/hard rejection, batch scheduling, policy update and steering paths. Did not execute tests or prove a whole-program absence of goal memory. Companion files: [agent scheduler](https://github.com/google-gemini/gemini-cli/blob/06d329873703ddabe8a842d962342ac4ad779e83/packages/core/src/agents/agent-scheduler.ts), [policy updater](https://github.com/google-gemini/gemini-cli/blob/06d329873703ddabe8a842d962342ac4ad779e83/packages/core/src/scheduler/policy-updater.ts), [injection service](https://github.com/google-gemini/gemini-cli/blob/06d329873703ddabe8a842d962342ac4ad779e83/packages/core/src/config/injectionService.ts). Updater and other companion paths were inspected as downloaded main snapshots, not separately hash-verified against the pin.

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed): YOLO and sandbox defaults

**Provenance.** Read the current official [configuration reference](https://geminicli.com/docs/reference/configuration/) through fetch-source, especially general.defaultApprovalMode, command-line arguments and Sandboxing. Undated rolling documentation; not the 0.1.13 incident-era configuration.

- Reference describes YOLO as automatically approving all calls, available through command-line flags. Quote: "automatically approves all tool calls" (Command-line arguments). As of October 17, 2026; original vendor documentation. ^c1-20261017-f1
- The reference says sandboxing is off by default but enabled by default when using YOLO: "Sandboxing is disabled by default" and "Sandbox is enabled when using --yolo or --approval-mode=yolo by default." (Sandboxing). Same date/provenance. These statements do not identify the selected backend, mounts or effective availability on a particular host. ^c1-20261017-f2

**Limits.** No-prompt mode and no-sandbox mode should not be equated. [[Gemini CLI Windows file loss - user issue 4586 and transcript]] explicitly reports no sandbox but leaves approval settings unknown. [[Gemini CLI sandboxing - profiles mounts and expansion]] preserves the current guide, including its distinction between tool-level and whole-process isolation.
