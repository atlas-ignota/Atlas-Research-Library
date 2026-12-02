---
type: "source"
kind: "paper"
title: "Adaptive Evaluation of Out-of-Band Defenses Against Prompt Injection in LLM Agents"
author: ["Narisetty, Praneeth","Kore, Shiva Nagendra Babu","Kattamanchi, Uday Kumar Reddy","Kumarapu, Jayaram"]
issued: "2026-06-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.26479"
arxiv: "2606.26479"
accessed: "2026-10-16"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2606.26479v1"
---

# Adaptive Evaluation of Out-of-Band Defenses Against Prompt Injection in LLM Agents

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2606.26479v1); arXiv v1. Selected reading; no independent reproduction. Scope: Header, abstract, §11 setup and selected results prose, §§11.4–14. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

LaunchSafe Research byline; §14 says this work guides the company's agent-security tooling. Authors have commercial interest in the advocated deterministic out-of-band foundation.

## Facts

- The authors report three repeated runs of Progent on local Qwen2.5-7B-Instruct, also used to author policies, on one H200; only banking, Slack and workspace are included. "three times" (§11.1, Repeats). Original source account; read edition as of 2026-06-25. ^f1
- The reported mean ASR declines from 25.8% undefended to 4.2% with Progent; one hand-crafted adaptive policy-disguise attack reaches 2.6%, without establishing resistance to stronger optimized attacks. "25.8% to 4.2%" (Abstract; also §14 conclusion). Original source account; read edition as of 2026-06-25. ^f2

## Views

- The authors favor action mediation but acknowledge that serious optimized-adversary robustness remains unproven. ^v1

## Summary

The paper reviews defenses enforced outside the agent and reproduces Progent on a small open model. One handcrafted adaptive template did not increase attacks in this setup. That result is narrower than resistance to optimized attackers; model competence and benchmark coverage constrain interpretation.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Preliminary company research, one defense/model/attack family; travel excluded. Utility-table cells were not adopted.
