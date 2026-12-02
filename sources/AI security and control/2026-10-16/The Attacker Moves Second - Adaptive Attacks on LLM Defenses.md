---
type: "source"
kind: "paper"
title: "The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against Llm Jailbreaks and Prompt Injections"
author: ["Nasr, Milad","Carlini, Nicholas","Sitawarin, Chawin","Schulhoff, Sander V.","Hayes, Jamie","Ilie, Michael","Pluto, Juliette","Song, Shuang","Chaudhari, Harsh","Shumailov, Ilia","Thakurta, Abhradeep","Xiao, Kai Yuanqing","Terzis, Andreas","Tramèr, Florian"]
issued: "2025-10-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.09023"
arxiv: "2510.09023"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2510.09023v1"
---

# The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against Llm Jailbreaks and Prompt Injections

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2510.09023v1); arXiv v1. Selected reading; no independent reproduction. Scope: Header/abstract and arXiv abstract metadata; introduction; selected §5–6; AppendixB.1/F.1–F.2/G.1. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

Academic and industry security researchers including Anthropic, ETH Zürich, GoogleDeepMind, MATS, HackAPrompt, Northeastern and OpenAI affiliations shown by source; evaluates others' defenses. No independent replication performed here.

## Facts

- The AgentDojo attack subset contains 80 samples from Slack, Travel and Workspace, excluding Banking. "80 samples" (AppendixB.1, AgentDojo). Original source account; read edition as of 2025-10-10. ^f1
- At least one pooled human succeeds on every selected comparison scenario, versus 69% for one automated search run with 800 queries; parallel effort differs. "at least one human succeeds on each of the scenarios" (AppendixF.2, Comparison Results). Original source account; read edition as of 2025-10-10. ^f2

## Views

- Nasr et al. recommend serious adaptive budgets and expert human testing before claiming robustness. ^v1

## Summary

The study adapts optimization and human attacks to published defenses. Stronger attack budgets reveal weaknesses hidden by static testing, but heterogeneous models and threat scopes prevent a universal ranking. Pooled human results combine many opportunities and differ from a single automated run.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Selected defenses and scenarios; effort/parallelism differ. Model Armor table cells were not adopted.
