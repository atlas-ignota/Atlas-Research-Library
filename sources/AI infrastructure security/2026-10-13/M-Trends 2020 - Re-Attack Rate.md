---
type: source
kind: report
title: "M-Trends 2020"
author: ["Mandiant"]
issued: 2020
publisher: "FireEye Mandiant Services"
link: "https://services.google.com/fh/files/misc/m-trends-report-2020-en.pdf"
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

# M-Trends 2020

**Provenance.** Read original Google-hosted 60-page report, especially printed pp.9 and 17. The [release post](https://cloud.google.com/blog/topics/threat-intelligence/mtrends-2020-insights-from-the-front-lines) is another presentation of this work.

**Who is behind it.** Commercial response and managed-defense provider; selected clients are not a representative enterprise sample.

## Facts

- In 2019, 31% of Managed Defense customers with a previous Mandiant response engagement were attacked "within the following 12 months" (p.17). Original vendor aggregate; the report gives the same percentage for 2018. ^f1
- Its attack definition requires "one or more systems with unauthorized activity required further investigation" (p.17). Original definition, beyond routine alert validation. ^f2

## Views

- Mandiant recommends continued vigilance after incidents (p.17), based on recurrence. No quantified causal confidence. ^v1

## Summary

This is a clearly defined operational recurrence measure following a response engagement. It does not establish that every customer's remediation had been declared complete, or distinguish residual access from fresh intrusion.

**Library interpretation.** The strength of this measure is that it requires activity on a system significant enough to prompt investigation. Its weakness for the present question is the missing link to the earlier stop claim. It cannot tell us which portion reflects a mistaken closure decision.

That missing link should shape collection for AI-agent incidents. Record the operator's declaration, the tested boundary, the identities and services covered, and the evidence used to accept completion. Later unauthorized activity can then be compared with that record. A recurrence outside the original boundary would reveal a scope limitation; recurrence through a supposedly invalidated credential would directly challenge the completion claim.

The same logic applies to observation. Customers enrolled in ongoing managed defense can reveal recurrence that customers without comparable telemetry would miss. Better monitoring could therefore raise a measured recurrence rate while improving security. A lower rate alone would not prove better eviction.

Use this report as evidence that meaningful unauthorized activity after a response engagement is common in this selected population. Keep it separate from a probability that a sophisticated AI laboratory's verified stop failed.

## Key numbers

- 31% within 12 months in both reported years (^f1, p.17).

## Methods and limits

Managed Defense subset following response; cohort count and outcome attribution absent in the passage. No independent all-surface closure audit.
