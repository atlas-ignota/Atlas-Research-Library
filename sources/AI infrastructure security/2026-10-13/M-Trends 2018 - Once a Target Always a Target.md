---
type: source
kind: report
title: "M-Trends 2018"
author: ["Mandiant"]
issued: 2018
publisher: "FireEye"
link: "https://www.fireeye.com/content/dam/collateral/en/mtrends-2018.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# M-Trends 2018

**Provenance.** Read the original report's indexed p.24 passage at the [Carahsoft-hosted PDF](https://static.carahsoft.com/concrete/files/6615/3435/1483/mtrends-2018.pdf). Direct PDF opening failed; no claim of reading the full report. Found through the post-remediation statistic.

**Who is behind it.** FireEye/Mandiant's response and managed-detection business, reporting selected service customers.

## Facts

- 56% of managed-detection customers previously receiving Mandiant response were "targets of at least one significant attack" during 19 months (p.24; 2017 data). Original vendor aggregate; its definition includes spear phishing. ^f1
- 49% of customers with at least one significant attack were "successfully attacked again within one year" (p.24). Original aggregate; this denominator is not stated as all remediated response clients. ^f2
- Among customers with multiple significant attacks, 86% had "more than one unique attacker" (p.24). Original aggregate. ^f3

## Views

- Mandiant argues prior targets remain attractive (p.24). Descriptive assessment, without causal estimates. ^v1

## Summary

Three differently conditioned percentages are often collapsed into one recurrence claim. Neither renewed targeting nor multiple attacker identities establishes that an earlier eviction failed.

**Library interpretation.** The denominator is part of the evidence, not a detail that can be discarded when moving a number into a strategy model. A rate conditioned on a significant attack describes a different population from a rate conditioned on declared remediation. A success label also needs an operational definition before it can be equated with usable access or continued execution.

Multiple intruders create another verification problem. Removing the tools and accounts associated with the identified actor can leave another actor's foothold outside the investigated story. An exercise should therefore search for unauthorized access independently of the initial attribution, and record the observation boundaries.

This report is useful for challenging a single-actor recovery narrative. It is less useful for choosing a numeric assurance threshold.

## Key numbers

- 56%/19 months, 49%/one year, 86%/multiple-attack subset (^f1–^f3).

## Methods and limits

Indexed primary passage only; no raw cohort sizes. Definition, denominator and window differ across the figures. No residual-versus-fresh-access split.
