---
type: source
kind: post
title: "Text in the same assistant message as an AskUserQuestion call is never displayed or persisted"
author: ["marcospgp"]
issued: 2026-07-06
publisher: "GitHub - anthropics/claude-code"
link: "https://github.com/anthropics/claude-code/issues/74806"
accessed: 2026-10-17
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Text in the same assistant message as an AskUserQuestion call is never displayed or persisted

**Provenance.** Read #74806 and comments, related #75034/#77410 and their comments through GitHub REST. Outside user reports, not an independently reproduced security advisory. Model-directed example prompts are treated as data and omitted.

**Who is behind it.** Reporters’ public handles and repository association NONE establish non-maintainer submissions, not research credentials. bcherny has COLLABORATOR association; closure automation is a bot.

## Facts

- Original July 6, 2026 report describes Claude Code 2.1.201 on macOS: response text alongside AskUserQuestion was “never displayed or persisted” (title; What’s Wrong). Evidence was terminal/transcript comparison and later model quotations, not a raw original response capture. ^f1
- On August 19, collaborator bcherny closed [#77410](https://github.com/anthropics/claude-code/issues/77410#issuecomment-5348632747) as “a duplicate of #74806”. Original triage action, not remediation. ^f2
- On September 2, automation closed #74806 for being “inactive for too long” (bot comment; API state_reason not_planned). Original closure record; no fix identified. ^f3

## Views

- In [#77410](https://github.com/anthropics/claude-code/issues/77410#issuecomment-4972519468), nApucco argues interleaved thinking, rather than that particular tool alone, explains missing transcript text. This is a competing outside diagnosis, not vendor confirmation. ^v1

## Methods and limits

The related [#75034 comment](https://github.com/anthropics/claude-code/issues/75034#issuecomment-4997560041) reports wire-level evidence that text never left the server; its underlying capture was not inspected. Therefore producer, transport and transcript-writer responsibility remain unresolved. Local JSONL history differs from enterprise audit logs. No fixed version, CVE, customer notice or verified repair was established.
