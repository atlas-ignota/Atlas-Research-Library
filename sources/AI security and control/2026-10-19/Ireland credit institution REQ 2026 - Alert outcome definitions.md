---
type: "source"
kind: "report"
title: "Guidance Notes: Risk Evaluation Questionnaire - Credit Institutions (version 2.1)"
author: ["Central Bank of Ireland"]
issued: "2026-07-21"
publisher: "Central Bank of Ireland"
link: "https://www.centralbank.ie/regulation/anti-money-laundering-and-countering-the-financing-of-terrorism/sector-specific-ml-tf-risk-evaluation-questionnaire"
report-number: "REQ Credit Institutions v2.1"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["AML alert workloads, coverage gaps and outcome definitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guidance Notes: Risk Evaluation Questionnaire - Credit Institutions (version 2.1)

**Provenance.** Read the current guidance PDF's document history and section 8.13, pp. 115-116, from the [credit institution ZIP](https://www.centralbank.ie/docs/default-source/regulation/amld-/ml-tf-risk-evaluation-questionnaire/credit-institution-files.zip?sfvrsn=acf6c1a_10). PDF member: Credit Institution Files v2.1/Credit Institutions - REQ Guidance Notes v2.1.pdf. The history's v2.1 row gives July 21, 2026 on printed p. 3; the extracted cover date is garbled. Old indexed standalone guidance links returned 404.

**Who is behind it.** The Irish banking supervisor's reporting instructions, not a bank vendor evaluation. The document defines supervisory data collection; it does not publish aggregate institution responses or a measured industry error rate.

## Facts

- Institutions report each rule/model's alert, true-positive and false-positive counts, "even those with no alerts" in the preceding calendar year (section 8.13, p. 115). Original reporting instruction in v2.1, dated July 21, 2026; manual and automated processes are included. ^f1
- True positives lead individually or together to an STR filing; alerts "closed without an STR filing" are classified as false positives (section 8.13, p. 115). Same edition; original operational definition. It measures a filing disposition, not whether the transaction was adjudicated lawful or criminal. ^f2
- Alerts triggered but still unresolved on December 31 count among alerts but "not as a true positive or as a false positive" (section 8.13, p. 115). Same edition; original year-end counting rule. Therefore the three reported counts need not partition as total = true positives + false positives. ^f3

## Views

- No empirical performance assessment is supplied in the sections read; these are reporting conventions. ^v1

## Summary

This source anchors the meaning of one supervisor's monitoring statistics. Per-rule reporting includes zero-output rules and separates generated alerts from resolved outcomes. Its false-positive label follows closure without an STR, whereas the FCA HSBC notice uses a narrower technical-error definition.

## Key numbers

- Reporting interval: preceding calendar year; unresolved status assessed at December 31 (p. 115).
- Version 2.1 date: July 21, 2026 (history, p. 3). No measured alert rate is published here.

## Methods and limits

Instructions establish counting conventions, not observed quality or rates. Grouping several alerts into one STR further separates alert counts from report counts. To compute a rate from institution returns, specify whether its denominator includes unresolved alerts and how cohorts are aligned.
