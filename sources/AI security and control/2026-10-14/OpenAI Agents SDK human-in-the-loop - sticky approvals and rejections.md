---
type: source
kind: webpage
title: "Human-in-the-loop (OpenAI Agents SDK for Python documentation)"
author: ["OpenAI"]
publisher: "OpenAI (openai-agents-python documentation)"
link: "https://openai.github.io/openai-agents-python/human_in_the_loop/"
accessed: 2026-10-14
tier: 3
areas: ["AI security and control"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OpenAI Agents SDK human-in-the-loop: sticky approvals and rejections

**Provenance.** Developer documentation page for OpenAI's open-source Python Agents SDK. Read through `fetch-source` on 2026-10-14. Found by a reader sub-agent surveying framework denial semantics. Undated.

**Who is behind it.** OpenAI documenting its own library. Describes mechanisms that developers wire into their own agents; it says nothing about how models behave after a rejection.

## Facts

- **Per-call decisions by default; "always" decisions last for the run.** Approvals "are scoped to the specific call ID; pass always_approve=True or always_reject=True to persist the same decision for future calls to the same tool identity during the rest of the run" (§How the approval flow works). As of 2026-10-14. ^f1
- **Sticky decisions survive pause and resume.** They "are stored in the run state, so they survive state.to_string() / RunState.from_string(...) ... when you resume the same paused run later" (same section). Nothing in the page carries a decision across separate runs. For hosted MCP tools, the identity is "the combination of server_label and tool name". ^f2
- **What the model is told.** "By default, a rejected tool call returns the SDK's standard rejection text back into the run". Developers can set run-wide text through `RunConfig.tool_error_formatter` or per call through `rejection_message=` (§Custom rejection messages). The page shows no default instruction against working around a rejection. ^f3

## Views

- None stated. This is reference documentation.
