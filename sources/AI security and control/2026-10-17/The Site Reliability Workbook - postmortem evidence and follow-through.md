---
type: source
kind: book
title: "The Site Reliability Workbook"
author: ["Google"]
issued: 2018
publisher: "O'Reilly Media"
link: "https://sre.google/workbook/table-of-contents/"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Safety investigation recommendations and verified follow-through"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Site Reliability Workbook — postmortem evidence and follow-through

**Provenance.** Read [Chapter 10's case study and follow-up sections](https://sre.google/workbook/postmortem-culture/) and [Appendix C](https://sre.google/workbook/postmortem-analysis/). This note covers those sections, not the whole book. Chapter byline: Daniel Rogers, Murali Suriar, Sue Lueder, Pranjal Deo, Divya Sudhakar, with Gary O'Connor and Dave Rensin.

**Who is behind it.** Google practitioners assessing their employer; real cases are edited/redacted for publication. Provider testimony, not independent outcome evaluation.

## Facts

- Appendix C uses "thousands of postmortems" over 2010–2017; binary/configuration pushes account for 37%/31% of triggers (Table C-1; HTML rows checked). As of 2018; original aggregate analysis. Exact incident and service counts unspecified. ^f1
- A similar satellite incident occurred three years later; prior actions "dramatically reduced the blast radius and rate" (Chapter 10, Case Study). As of 2018; original qualitative claim, without effect size or control. ^f2
- The closure dashboard is "a mockup" (Chapter 10, Postmortem follow-up). As of 2018; illustrative, not a completion cohort. ^f3

## Views

- Authors recommend rewarding action closeout and investigating repeated incidents, alongside writing postmortems (Reward Postmortem Outcomes; Repeating incidents). ^v1

## Summary

Google describes centralized bug-linked follow-up and a recurrence with reportedly reduced harm.

## Key numbers

Trigger proportions describe incident composition, not fulfilled commitments.

## Methods and limits

No closure denominator or verified prevention rate. Three years is between similar events, not repair latency. Cases do not establish the causal effect of the wider postmortem program.
