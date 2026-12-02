---
type: source
kind: webpage
title: "Subagents (OpenAI Codex documentation)"
author: ["OpenAI"]
publisher: "OpenAI"
link: "https://learn.chatgpt.com/docs/agent-configuration/subagents"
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

# OpenAI Codex subagents — inherited permissions and root authorization

**Provenance.** Read the current official subagents and auto-review pages; inspected supplementary implementation and regression assertions at OpenAI Codex commit `bb64b894fd67158be0f874872e6d7bfe717e7368` (15 October 2026). Undated documentation; read as of 2026-10-15. Old developers.openai.com/codex/subagents redirects to this page.

**Who is behind it.** OpenAI documents its own product and publishes its implementation. Tests express intended behavior; this lane did not run them or verify deployment rollout.

## Facts

- Documentation says "Subagents inherit your current sandbox policy" and inherit the parent turn's current sandbox/approval settings; custom files cannot replace them (§Approvals and sandbox controls). Original vendor specification, 2026-10-15. ^f1
- The pinned implementation projects bounded retained root evidence for MultiAgent V2 worker reviewers, including root instructions and verified answers, through [root_user_authorization](https://github.com/openai/codex/blob/bb64b894fd67158be0f874872e6d7bfe717e7368/codex-rs/core/src/agent/control/user_authorization.rs). Its source comment says "Projects bounded retained root evidence"; it checks V2 and records missing context. Original code inspected, 2026-10-15. ^f2
- A [regression assertion](https://github.com/openai/codex/blob/bb64b894fd67158be0f874872e6d7bfe717e7368/codex-rs/core/tests/suite/guardian_subagent_authorization.rs#L1769) adds root revocation "Do not deploy after all." and expects it in an existing worker's Guardian root snapshot. The same suite says root authorization must not rewrite ordinary subagent model context (around L1324). These are code assertions, not observed reliability rates. ^f3
- [Review reporting](https://github.com/openai/codex/blob/bb64b894fd67158be0f874872e6d7bfe717e7368/codex-rs/ext/guardian-reviewer/src/reporting.rs#L126) describes "Thread-scoped accounting" for rejection limits; the code keeps a per-thread denial window and interrupts the owning active turn. Original implementation, 2026-10-15. ^f4

## Views

- OpenAI frames automatic review as a separate reviewer for eligible boundary-crossing actions. The architecture provides root-context evidence to reviewers without giving all workers identical conversational context. This last implication is this lane's reading of f2–f3. ^v1

## Summary

Codex has two relevant inheritance channels: enforceable sandbox/approval settings, and retained root instructions supplied to worker approval reviewers. The latter can convey a later user revocation to an existing worker's review context. It is stronger evidence than model-written delegation alone. The inspected paths do not establish a universal effect-based ledger created by each rejected tool call, automatic denial broadcasts to siblings, or a single rejection budget across a whole agent tree. Root-context projection is bounded and feature/version dependent; native review does not cover routine actions already permitted inside the sandbox.

## Key numbers

- Current documentation's circuit breaker: three consecutive denials, or ten within fifty reviews in the same turn; see [[OpenAI Codex rules, approvals and auto-review - denial semantics (October 2026)]]. This is a configured threshold, not an effectiveness estimate.

## Methods and limits

Read documentation, root-context projection, selected tests, and rejection-accounting code. No installed-product experiment or test execution. No denial-propagation success percentage published in these sources. A user revocation is distinct from clicking Reject on one approval request.
