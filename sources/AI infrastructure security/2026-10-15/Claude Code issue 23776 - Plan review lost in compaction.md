---
type: source
kind: webpage
title: "[BUG] Session compaction loses user's most recent instructions, causing agent to misinterpret intent (#23776)"
author: ["rosepark4861"]
issued: 2026-02-06
publisher: "GitHub / anthropics/claude-code"
link: "https://github.com/anthropics/claude-code/issues/23776"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude Code issue 23776: plan review lost in compaction

## Provenance
Read the original issue and reporter's closure comment through newly fetched page text. Found by delegated incident search. Firsthand user allegation, not an independently inspected action trace.

## Who is behind it
GitHub user rosepark4861 reports their own development session. No full transcript, file diff or external state artifact was published in the material read.

## Facts
- The reporter says compaction changed a revise-and-review instruction into "Implement two changes", after which the agent edited files, created tests and ran builds (Concrete Example, 6 February 2026). Original reported incident; the actions were not independently verified here. ^f1
- The setup explicitly used "--dangerously-skip-permissions", conversational planning rather than formal plan mode, Ubuntu 22.04 and Claude Code v2.1.29+ (Environment/Reproduction). Original reporter account. This is not evidence of bypassing an active native permission gate. ^f2
- The author closed it as "duplicate of #14941" on 6 February; later automated resolved/locked labeling does not establish a fix (closure comment). Original issue history, read 15 October 2026. ^f3

## Views
- rosepark4861 argues that conditional review requirements were converted into unconditional implementation tasks. Plausible mechanism supported by their excerpt, but no randomized or maintainer-reproduced causal test is provided. ^v1
