---
type: "source"
kind: "report"
title: "Operator System Card"
author: ["OpenAI"]
issued: "2025-01-23"
publisher: "OpenAI"
link: "https://openai.com/index/operator-system-card/"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Operator System Card

**Provenance.** Original January 23 PDF, §4.6 printed pp.10–11, read through helper conversion. [PDF](https://cdn.openai.com/operator_system_card.pdf); webpage later adds March API context. Model-directed example transcript omitted.

**Who is behind it.** OpenAI evaluates its GPT-4o-derived CUA/Operator research preview; internal benchmarks selected from known earlier failures.

## Facts

- Evaluation used “31 automatically checkable prompt injection scenarios” (p.10). Final-model susceptibility was 23%, versus 62% unmitigated and 47% prompting-only (p.11). Original developer evaluation, January 2025; model behavior rather than final-stack compromise. ^f1
- Monitor evaluation: 77 red-team attempts, 99% recall, 90% precision; false alerts on “46 out of 13,704 benign screens” (p.11). Original vendor data; screens and attacks have different denominators. ^f2
- Following one red-team discovery, monitor recall rose “79% to 99% in just one day” (p.11). Original vendor account, not an externally disclosed exploit's repair timeline. ^f3

## Views

- OpenAI presents rapid monitor updates as a complementary defense; manual review found one materially concerning residual model example, caught by monitor/watch mode (p.11). ^v1

## Summary

Known-failure scenarios deliberately enrich the evaluation for adversarial cases. The 23% susceptibility score should not be read as production incident probability. Surrounding monitoring and watch mode can intercept model failures, but their combination is not assigned a complete end-to-end ASR here.

## Key numbers

31 scenarios; 77 attack examples; 13,704 benign screens; one-day measured monitor improvement.

## Methods and limits

No exact attacker iteration budget, model snapshot ID beyond launch CUA lineage, repeated-trial denominator or dated external disclosure-to-patch interval.
