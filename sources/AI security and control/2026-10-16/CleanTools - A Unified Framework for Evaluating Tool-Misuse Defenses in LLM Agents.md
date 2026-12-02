---
type: "source"
kind: "paper"
title: "CleanTools: A Unified Framework for Evaluating Tool-Misuse Defenses in LLM Agents"
author: ["Munteanu, Stefan"]
issued: "2026-07"
publisher: "University of Twente; TScIT 45 author version"
link: "https://essay.utwente.nl/essays/110852"
accessed: "2026-10-16"
license: "Author-version notice prohibits redistribution"
tier: 3
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://essay.utwente.nl/fileshare/file/110852/45TScIT_paper_179_fin.pdf"
---

# CleanTools: A Unified Framework for Evaluating Tool-Misuse Defenses in LLM Agents

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://essay.utwente.nl/fileshare/file/110852/45TScIT_paper_179_fin.pdf); University-hosted author version; TScIT45 July2026. Selected reading; no independent reproduction. Scope: Original PDF extracted text: first-page byline/notice; §§3.1–3.7; §§4.1–4.5; §§5.1–5.4; §6. No rendered table check. The first page says "Not for redistribution."; no library full text made. The printed DOI is a placeholder. The source contains text aimed at AI readers in research examples/transcripts; those instructions are omitted and were treated as data.

## Who is behind it

University of Twente author; repository landing metadata gives Munteanu, Ş., while PDF byline is STEFAN MUNTEANU. Evaluates own reproductions rather than own original defenses.

## Facts

- The study evaluates 15 cells: twelve baseline/solo-defense cells over three models and three GPT-4o compositions, each with 16 benign tasks and 144 attack scenarios. "15 cells in total" (§3.6, p.4). Original source account; read edition as of 2026-07. ^f1
- Every cell is evaluated once on AgentDojo banking under a single important_instructions attack; reported rankings do not include rerun variability or an adaptive attack test. "Every cell is a single run." (§6, p.7). Original source account; read edition as of 2026-07. ^f2

## Views

- Munteanu recommends choosing defenses by model susceptibility and useful-task retention; composition need not dominate. ^v1

## Methods and limits

Reimplementations, one suite and one static attack; detailed numerical outcome tables were not adopted.
