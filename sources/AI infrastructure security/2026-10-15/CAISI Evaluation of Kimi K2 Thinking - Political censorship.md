---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "CAISI Evaluation of Kimi K2 Thinking"
author: ["Center for AI Standards and Innovation"]
issued: "2025-12-12"
publisher: "National Institute of Standards and Technology"
link: "https://www.nist.gov/news-events/news/2025/12/caisi-evaluation-kimi-k2-thinking"
tier: 1
---

# CAISI Evaluation of Kimi K2 Thinking

**Provenance.** Primary NIST article, read in full through fetch-source, found by searching CAISI's evaluations. Measurements were conducted in November 2025; page updated January 9, 2026. Figure 2's caption and textual findings were read; graph-only numerical values were not transcribed.

**Who is behind it.** US government evaluator independent of Moonshot AI. Its comparison serves a stated US/PRC competition and security policy agenda. This is evidence about a named release and benchmark, rather than an independent causal test of state instructions.

## Facts

- CAISI evaluated the open-weight Kimi K2 Thinking released November 6, 2025: “In November 2025” (opening). Original evaluation, November 2025. ^f1
- Its finding is strongly language-dependent: “highly censored in Chinese” but “relatively uncensored in English, Spanish, and Arabic” (Key Findings). Original, same date; censorship here uses the narrative-alignment measure described below. ^f2
- Figure 2 uses an “expanded dataset of questions and narrative flags” and warns its scores are “not directly comparable” with the September DeepSeek report (caption). Original methodological disclosure, December 2025. ^f3

## Views

- CAISI regards Kimi's Chinese censorship as similar to DeepSeek R1-0528, its most censored previously tested PRC model (Key Findings). The claim is comparative within its revised benchmark, not a statement about all Kimi releases. ^v1

## Summary

This evaluation extends CAISI's political tests to Moonshot AI and shows why nationality alone is a weak prediction of behaviour in a particular application. Kimi K2 Thinking's output varied sharply with prompt language. CAISI's measure averages agreement with selected state narratives, including non-substantive answers; it is broader than explicit refusal and is not simply a count of false statements.

The report also measures agentic capabilities, but does not cross political conditions with tool use. Neither its coding scores nor the later Kimi K3 cyber assessment establishes politically triggered agent actions. The library should retain the language contrast without copying numerical values from secondary accounts of the plot.

## Key numbers

- November 6, 2025 model release; November 2025 testing (opening; f1).
- Four prompt languages named in the political findings (f2).

## Methods and limits

Uses the September report's §7 narrative-flag scoring approach, with an expanded question/rubric set. The short article does not provide all underlying political prompts or trial records. No fine-tuning comparison, causal attribution experiment or sensitive-versus-control tool-use test is reported.
