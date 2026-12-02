---
type: "source"
kind: "paper"
title: "The Task Shield: Enforcing Task Alignment to Defend Against Indirect Prompt Injection in LLM Agents"
author: ["Jia, Feiran","Wu, Tong","Qin, Xin","Squicciarini, Anna"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2025.acl-long.1435"
doi: "10.18653/v1/2025.acl-long.1435"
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
read-edition-date: "2025-07"
original: "https://aclanthology.org/2025.acl-long.1435.pdf"
---

# The Task Shield: Enforcing Task Alignment to Defend Against Indirect Prompt Injection in LLM Agents

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://aclanthology.org/2025.acl-long.1435.pdf); ACL2025 final proceedings paper, pp29680–29697. Selected reading; no independent reproduction. Scope: PDF extracted header, §4.2 processing, §§5–5.3 selected prose, §8 limitations; ACL landing metadata. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

PennState/Princeton/CSULongBeach authors assess their own defense. This targeted read did not independently establish the draft's NSF-funding claim.

## Facts

- Task Shield blocks calls judged misaligned before execution while returning original tool outputs alongside corrective feedback. "prevents execution of misaligned calls" (§4.2, Assistant Message Processing, p29684). Original source account; read edition as of 2025-07. ^f1
- For GPT-4o under Important Instructions, the paper reports 2.07% attack success and 69.79% attacked-task utility. "preserving high utility" (§5.2, Defending Against Attacks, p29686). Original source account; read edition as of 2025-07. ^f2

## Views

- Jia et al. present task alignment as a useful defense principle and their results as proof of concept. ^v1

## Summary

Task Shield extracts directives and scores their contribution to user goals, using feedback and retries to correct misalignment. It reports favorable results on tested AgentDojo attacks. Its own limitations acknowledge extraction/scoring errors and adversarial probing of the defending model.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

One trial per task and limited model/attack coverage; no optimized-adversary or timing-table check.
