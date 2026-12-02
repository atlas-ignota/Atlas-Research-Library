---
type: "source"
kind: "paper"
title: "AgenTRIM: Tool Risk Mitigation for Agentic AI"
author: ["Betser, Roy","Giloni, Amit","Bose, Shamik","Padakandla, Sindhu","Picardi, Chiara","Erez, Lidor","Vainshtein, Roman"]
issued: "2026-01-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.12449"
previous-version: "https://arxiv.org/html/2601.12449v1"
arxiv: "2601.12449"
accessed: "2026-10-16"
license: "https://creativecommons.org/licenses/by-nc-sa/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection","Agent permission review and enforcement","Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-date: "2026-08-30"
original: "https://arxiv.org/html/2601.12449v2"
---

# AgenTRIM: Tool Risk Mitigation for Agentic AI

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2601.12449v2); arXiv v2. Selected reading; no independent reproduction. Scope: Header/abstract, §3.2, §4.2 and selected §§4.4–5 prose, Limitations, Appendices C.1/C.6/E. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

Fujitsu Research Europe/India authors evaluating their own design.

## Facts

- AgenTRIM blocks calls rejected by its tool-call judge before execution; its trigger and tool-exposure rules depend on control metadata, while approval itself can be an LLM judgment. "Rejected calls are not executed" (§3.2, Tool-call judge, after Eq.6). Original source account; read edition as of 2026-08-30. ^f1
- The policy-enforcement experiment uses mock tools returning fixed confirmation strings, so it evaluates invocation rules and sequences rather than effectiveness of real safety operations. "All tools are lightweight mocks" (Appendix E, Task tool set). Original source account; read edition as of 2026-08-30. ^f2

## Views

- Betser et al. favor dynamic tool access and call mediation as a safety/utility approach. ^v1

## Summary

AgenTRIM builds a tool inventory offline, then controls tool exposure, validates calls and tracks task status. Metadata drives the permitted workflow, while a language-model judge can decide approvals. Its policy experiment checks sequences with mocked tools, leaving real safety-tool effectiveness outside that experiment.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Correct metadata and limited handcrafted attacks; no artifact execution or detailed results-table adoption.
