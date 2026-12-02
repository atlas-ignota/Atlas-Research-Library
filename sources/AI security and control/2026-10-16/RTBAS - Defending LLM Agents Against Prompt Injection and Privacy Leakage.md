---
type: "source"
kind: "paper"
title: "RTBAS: Defending LLM Agents Against Prompt Injection and Privacy Leakage"
author: ["Zhong, Peter Yong","Chen, Siyuan","Wang, Ruiqi","McCall, McKenna","Titzer, Ben L.","Miller, Heather","Gibbons, Phillip B."]
issued: "2025-02-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.08966"
arxiv: "2502.08966"
accessed: "2026-10-16"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection","Agent permission review and enforcement","Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-date: "2025-02-14"
original: "https://arxiv.org/html/2502.08966v2"
---

# RTBAS: Defending LLM Agents Against Prompt Injection and Privacy Leakage

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2502.08966v2); arXiv v2. Selected reading; no independent reproduction. Scope: Header/abstract; §§5–7 selected; §§8.1.1–8.1.2; privacy setup/results prose; acknowledgments. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

CMU authors, Miller also Two Sigma. Supported partly by CMU Parallel Data Lab/WebAssembly Research Center/CyLab and NSF2211882; evaluates its own design.

## Facts

- The prompt-injection evaluation skips policy-violating calls rather than simulating a user's approval decision. "skipped and unperformed" (§8.1.1, Experimental setup). Original source account; read edition as of 2025-02-14. ^f1
- The attention-based dependency classifier reports81% test accuracy on a dataset collected from40 labeled AgentDojo cases; this does not by itself measure containment. "81% test accuracy" (§7.2, Implementation and Deployment). Original source account; read edition as of 2025-02-14. ^f2

## Views

- Zhong et al. argue screener errors primarily affect utility under correct labels and compliant tool semantics. ^v1

## Summary

RTBAS propagates information-flow labels and selectively masks restrictive irrelevant regions before generation. A runtime checks policies and can request confirmation. Its benchmark skips suspicious calls, leaving actual approval behavior outside the experiment; dependency-classifier accuracy is a separate component metric.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Trusted labels and tools, including a high-integrity user-text exception; no measured human-confirmation outcome.
