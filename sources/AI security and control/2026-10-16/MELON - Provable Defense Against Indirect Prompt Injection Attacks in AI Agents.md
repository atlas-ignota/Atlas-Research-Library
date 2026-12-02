---
type: "source"
kind: "paper"
title: "MELON: Provable Defense Against Indirect Prompt Injection Attacks in AI Agents"
author: ["Zhu, Kaijie","Yang, Xianjun","Wang, Jindong","Guo, Wenbo","Wang, William Yang"]
issued: "2025-02-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.05174"
arxiv: "2502.05174"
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
read-edition-date: "2025-06-10"
original: "https://arxiv.org/html/2502.05174v4"
---

# MELON: Provable Defense Against Indirect Prompt Injection Attacks in AI Agents

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2502.05174v4); arXiv v4; publisher landing checked, publisher PDF not compared. Selected reading; no independent reproduction. Scope: Header/abstract; §§3.1–3.4; §4.1 setup; §§4.4–5; acknowledgments; publisher landing. Other version: [PMLR publication](https://proceedings.mlr.press/v267/zhu25z.html); its PDF was not compared. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

UCSB and William & Mary byline; research supported in part by ARL and Microsoft AFMR; acknowledgments thank FAR AI, OpenAI and Berkeley RDI. Authors evaluate their own defense.

## Facts

- MELON's stated threat model assumes legitimate user tasks and defender access to all agent state while the attacker manipulates external tool-returned content. "all user tasks to be legitimate" (§3.1 threat model). Original source account; read edition as of 2025-06-10. ^f1
- MELON's tool-call comparison does not detect all response-only harms; authors list this among observed evasion mechanisms. "Since MELON only monitors tool calls" (§4.5, Response-Based Attacks). Original source account; read edition as of 2025-06-10. ^f2

## Views

- Zhu et al. favor behavior-based masking; their reinterpretation of some false positives reflects a stance on delegated external instructions. ^v1

## Summary

MELON reruns an agent with masked task history and compares tool actions. Actions surviving the masking may be driven by external instructions. The mechanism depends on the relation between task independence and maliciousness; response-only harm can bypass a tool-call monitor.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Conditional threat model and observed evasion mechanisms; no artifact or results-table verification.
