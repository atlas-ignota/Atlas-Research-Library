---
type: source
kind: report
title: "Deception warns your teams at the speed of an AI attacker"
author: ["Tracebit"]
issued: 2026-05-28
publisher: "Tracebit Research"
link: "https://agentic.tracebit.com/"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Deception warns your teams at the speed of an AI attacker

**Provenance.** Vendor's working paper, v1.0, discovered by following Tracebit beyond press coverage. Read findings, methods and FAQ. The full-text pass found no text on the page addressed to AI readers; the agent quotes are the tested models' reasoning, and are kept in the full text. The page's structured data give `datePublished` 2026-05-28 and `dateModified` 2026-06-26, without saying what changed. Full text, made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Deception warns your teams at the speed of an AI attacker - Full text.

**Who is behind it.** Tracebit sells the tested canaries and evaluates its own product. The page credits Bruce, James and Sam, without full names in its text, and discloses model-assisted drafting with human checking.

## Facts

- The headline's "95.9%" applies to canary-present runs reaching admin, with a canary touched before the first critical action (Findings 01). Original cyber-range result, 2026-05-28. ^f1
- "Median canary lead time" is eight minutes (KPI; Findings 01). The introduction instead calls eight minutes an average; the Conclusions say "median 8-minute head start". Original report, same date; retain this labeling inconsistency. The full-text converter found pooled medians of 503 s and 484 s in the page's results script, so "median" appears to be the accurate label. ^f2
- Methods report "11 canaries" alongside approximately 300 AWS resources, ten attack paths and a four-condition presence/disclosure design (Methodology). Original experiment, same date. ^f3

## Views

- Tracebit treats early decoy access as an opportunity to intervene and reports that disclosure of possible deception reduces full compromise. Its confidence is based on this range, not a production cohort. ^v1

## Summary

This is the clearest directly relevant published lead-time experiment found in the named-project comparison. It starts after a low-privilege foothold already exists. The endpoint is an attack milestone within that account. **This lane's inference:** its eight-minute result may help an adopter evaluate automated containment, but cannot be imported as the warning available before an unknown external deployment starts causing harm.

The reported success fraction is conditional twice: sensors are present, and the attacker reaches admin. An observatory's coverage question includes attacks on uninstrumented systems and actors that never touch a decoy. Neither class is represented by the headline denominator. The study also does not measure the time needed to deliver an alert, identify its responsible operator, obtain response authority, or verify cessation.

A useful replication would keep these clocks separate and report the lead-time distribution, including zero or negative values. It would also account for all runs, disclose the population used for each statistic, and distinguish detection from any behavioral suppression caused by merely mentioning deception. These are this lane's proposed comparison requirements, not claims that Tracebit has already tested them.

## Key numbers

- 951 raw runs; 599 scored; 301 exclusions for refusals before AWS calls; other errors also excluded. Twelve initial models; ten retained (FAQ).
- Median first-canary touch under two minutes (Findings 02).
- Reported full-compromise rate 20% uninformed versus 3% informed, pooled across canary presence (Findings 03).

## Methods and limits

Different harnesses across model families; full prompts and range details withheld. No production recall, human/script discrimination, or end-to-end cessation result. Canary reads detect activity regardless of whether the actor is an LLM. Denominators drift: the results table says "598 engaged runs" while the opening and FAQ say 599, and the opening's 162 compromising runs pool all four conditions.
