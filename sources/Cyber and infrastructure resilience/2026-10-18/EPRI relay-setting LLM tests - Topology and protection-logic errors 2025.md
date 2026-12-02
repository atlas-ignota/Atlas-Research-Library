---
type: "source"
kind: "article"
title: "Practical Application of AI-LLMs for Calculating Relay Settings"
author: ["McGuinness, Sean"]
issued: "2025"
publisher: "PAC World"
link: "https://www.pacw.org/practical-application-of-ai-llms-for-calculating-relay-settings"
accessed: "2026-10-18"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Relay settings management and engineering workforce"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Practical Application of AI-LLMs for Calculating Relay Settings

**Provenance.** Complete technical article read in helper text, found through protection-assistant searches. It identifies Issue 073 September 2025; reader also checked HTML publication metadata of November 23, 2025. Year retained because edition and web dates differ.

**Who is behind it.** EPRI Europe's senior technical executive for grid protection, formerly EirGrid protection/power-quality engineer. Relevant specialist experience; his organization conducts the tests. Models are deliberately unnamed, limiting replication.

## Facts

- EPRI tested "four off-the-shelf, commercially-available large-language models" through browser chat interfaces (opening). As of the reported 2024-2025 work; original laboratory evaluation using fictional documents and grid models. ^f1
- "None of the LLMs were able to consistently identify the busbar topology" (Single Line Diagrams). Same study; original observation, without a task count or confidence interval. ^f2

## Views

- McGuinness sees potential for assistance with relay calculations and document interpretation, but keeps responsibility with protection engineers. He recommends parallel testing against established workflows; this is not a claim of installed relay autonomy. ^v1

## Summary

Tests cover diagram extraction, short-circuit model interpretation, simulation outputs and settings rules. Several models handle text/model data well, but errors include wrong line or voltage association, mistaken topology and a protection-logic input. These can be consequential despite plausible explanations. Performance improves across versions in the author's account; the absent model identities, full prompts and repeated-trial statistics prevent a current product ranking.

## Key numbers

- Four commercial models; 39-bus and 570-bus model files (Grid Models and Simulation Output). These are test systems, not deployed utilities.

## Methods and limits

Research prompts, fictional specifications and diagrams; no real site information. No installed utility pilot, relay-setting upload, breaker actuation, prompt-injection attack or independent replicated result is documented.
