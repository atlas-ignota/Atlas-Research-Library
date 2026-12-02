---
type: "source"
kind: "paper"
title: "AirGapAgent: Protecting Privacy-Conscious Conversational Agents"
author: ["Bagdasarian, Eugene", "Yi, Ren", "Ghalebikesabi, Sahra", "Kairouz, Peter", "Gruteser, Marco", "Oh, Sewoong", "Balle, Borja", "Ramage, Daniel"]
issued: "2024-05-08"
publisher: "arXiv"
edition: "arXiv v2; first submitted May 8, 2024"
link: "https://arxiv.org/abs/2405.05175"
original: "https://arxiv.org/html/2405.05175v2"
doi: "10.48550/arXiv.2405.05175"
arxiv: "2405.05175v2"
accessed: "2026-10-20"
license: "arXiv perpetual non-exclusive license (article)"
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Agent privacy safeguards and action-level evaluation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AirGapAgent: Protecting Privacy-Conscious Conversational Agents

**Provenance.** Imported from dot escher's `AirGapAgent - Minimized Context and Disclosure-Score Tradeoffs.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** The researchers evaluate their own minimization design and model-based privacy norms; this supplies prototype evidence, without independent replication.

## Facts

- The minimizer receives trusted user context and is isolated from third-party messages; the conversational model receives its selected data subset. "does not allow any information from the third party to flow back to the minimizer module" (4.2 Context isolation; 4.1 for trusted base context). As of 2024-09-18; Original study or audit by the named authors/organization. ^f1

- The evaluation considers one question and one answer with synthetic profiles. Its privacy and utility scores measure different disclosure decisions rather than completed bookings. "single turn conversation" (2.1 Definitions; 5.3 Evaluation). As of 2024-09-18; Original study or audit by the named authors/organization. ^f2

## Views

- Bagdasarian and colleagues advocate separating data minimization from conversation, reasoning that an attacked conversational model can reveal only its reduced context. Confidence is not quantified in the checked passages. ^v1

## Summary

AirGapAgent limits disclosure by selecting data before a model communicates with a third party. Its simulated sharing tests show a privacy/utility tradeoff. Trusted initial context, fallible minimization, answer-matching metrics and inference from remaining attributes limit the claim; the study does not execute an entire booking workflow.

## Methods and limits

Single-turn synthetic-profile study with author-generated, manually inspected norms; no replication or workflow execution inspected.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2405.05175v2)
- arXiv v2; first submitted May 8, 2024
- [Canonical bibliographic record](https://arxiv.org/abs/2405.05175)
- ACM CCS 2024 version: DOI 10.1145/3658644.3690350; publisher access returned HTTP 403 in this session.

## Reproduction

AirGapAgent - Minimized Context and Disclosure-Score Tradeoffs - Full text preserves the inspected edition. See the dated full-text pass below for conversion scope and limits.
