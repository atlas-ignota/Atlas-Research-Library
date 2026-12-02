---
type: "source"
kind: "paper"
title: "Beyond OAuth: Task-Scoped Authorization for AI Agents via Natural Language Slices"
author: ["Sharma, Reshabh K","Jiang, Linxi","Chen, Shuo","Lin, Zhiqiang"]
issued: "2026-03-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.17170"
arxiv: "2603.17170"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection","Agent permission review and enforcement","Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-date: "2026-08-25"
original: "https://arxiv.org/html/2603.17170v2"
---

# Beyond OAuth: Task-Scoped Authorization for AI Agents via Natural Language Slices

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2603.17170v2); arXiv v2. Selected reading; no independent reproduction. Scope: Header/abstract; §§III-A/D, IV-C, V setup/results prose, VI discussion. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

University of Washington, Ohio State and Microsoft Research authors assess their own design.

## Facts

- PAuth's authorization guarantees assume correct server-side translation of the user's task into code, as well as authentic UI/TLS, truthful authoritative data and careful user review. "server’s LLM that can generate correct code" (§III-A, trusted computing base summary). Original source account; read edition as of 2026-08-25. ^f1
- Reported blocked adversarial calls mean escalation to a user permission dialog; they are not an absolute prohibition regardless of subsequent approval. "trigger a permission dialog with the user" (§V opening paragraph). Original source account; read edition as of 2026-08-25. ^f2

## Views

- Sharma et al. argue default denial usually turns translation errors into extra approvals; overly permissive rules remain a limitation. ^v1

## Summary

PAuth translates a signed user task into server-side rules over operations and operands. Signed provenance envelopes support checking derived values without trusting the agent. The generated rules themselves remain a trusted translation, and a blocked call enters an approval process rather than becoming irrevocably impossible.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Synthetic tasks and trusted translation; no formal proof of translation correctness or user-approval behavior.
