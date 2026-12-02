---
type: "source"
kind: "court-filing"
title: "United States v. TD Bank US Holding Company and TD Bank, N.A.: Statement of Facts (Attachment A)"
author: ["United States Department of Justice","TD Bank US Holding Company","TD Bank, N.A."]
issued: "2024-10-10"
publisher: "United States District Court for the District of New Jersey"
link: "https://www.justice.gov/media/1373351/dl"
report-number: "Case 2:24-cr-00668-ES; Document 4-1; Attachment A"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["AML alert workloads, coverage gaps and outcome definitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# United States v. TD Bank US Holding Company and TD Bank, N.A.: Statement of Facts (Attachment A)

**Provenance.** Admitted statement incorporated in the October 10, 2024 plea agreement, found through DOJ's case page. Read Attachment A's overview and paragraphs 24-47 and 72-74 in the [SEC-filed HTML edition](https://www.sec.gov/Archives/edgar/data/947263/000119312524268446/d868035dex992.htm). The DOJ PDF extraction contains only docket headers; it was not mistaken for the document's text. SEC reproduces the same 35-page statement, which is retained below.

**Who is behind it.** Prosecutors' investigative account stipulated true and accurate by both defendants, including responsibility for employee conduct. Some facts came from third parties through the government investigation. Stronger admission status than a complaint or a regulator's neither-admitted-nor-denied findings; underlying bank data and independent replication are not supplied.

## Facts

- For January 1, 2018-April 12, 2024, automated AML monitoring omitted "92% of transaction volume and 74% of transaction value" (paragraph 33, printed p. 15). As admitted October 10, 2024; original stipulated investigative finding. Volume here counts transactions; the dollar-value share is a different denominator. ^f1
- The same omission comprised "over 14.6 billion unmonitored transactions and over $18.3 trillion in unmonitored transaction value" (paragraph 33, p. 15). Same period and admission; original finding. It expressly includes lower- and higher-risk transactions: these amounts are not amounts proven laundered. ^f2
- From at least 2014 to late 2022 the bank "failed to implement any new transaction monitoring scenarios" (paragraph 30, p. 14). As admitted October 10, 2024; original finding, alongside a failure to make substantive parameter changes. This is a scenario-maintenance period, distinct from f1's quantified coverage period. ^f3
- From 2018 through 2022 TD conducted quantitative threshold testing on "only one of its approximately 40 U.S. transaction monitoring scenarios" (paragraph 40, p. 18). Same admission; original finding. Paragraph 35 separately describes wire-oriented thresholds that were unsuitable for Zelle. ^f4
- During delayed account closures in 2018-2021, customers already judged outside TD's AML risk tolerance conducted "an additional $5.16 billion in transaction activity" (paragraph 74, p. 35). Same admission; original finding. This measures post-decision activity, not the full monitoring gap or proven criminal proceeds. ^f5

## Views

- DOJ and the defendants' stipulated account attributes persistent gaps to a flat-cost budget mandate, legacy technology, and management decisions to reduce review costs despite warnings (paragraphs 6, 32, 39-47, pp. 3-4, 14-22). It is an admitted causal account, not a controlled estimate of each factor's effect. ^v1

## Summary

The statement distinguishes several stages of failure: transactions omitted from automated screening, obsolete or unsuitable scenarios, limited threshold testing, delayed human follow-up, and delayed closure after a decision to exit a customer. Its most useful quantitative finding separates transaction count from transaction value. Between January 2018 and April 2024, 92% by count and 74% by value went outside the automated AML monitor, exceeding 14.6 billion transactions and USD18.3 trillion. Those totals mix legitimate and suspicious activity.

The source also supplies a maintenance history. No new monitoring scenarios were implemented from at least 2014 to late 2022, and only one of roughly forty scenarios received quantitative threshold testing in 2018-2022. Zelle activity was initially routed through wire scenarios with thresholds unsuitable for the product. Paragraphs 39-41 describe changes aimed at reducing alert volumes and associated review costs rather than expanding risk coverage.

The USD5.16 billion post-exit-decision flow is a separate failure endpoint. It shows that recognizing risk and making an account-closure decision did not ensure timely execution. None of these measurements provides a population false-positive rate, a false-negative rate against known criminal ground truth, or a national benchmark.

## Key numbers

- January 1, 2018-April 12, 2024: 92% by count / 74% by value; over 14.6 billion transactions / over USD18.3 trillion (paragraph 33, p. 15).
- 2018-2022: one of approximately forty scenarios quantitatively tested (paragraph 40, p. 18).
- 2018-2021: USD5.16 billion in additional activity after the decision to close relevant accounts (paragraph 74, p. 35).

## Methods and limits

An admitted enforcement reconstruction, not a prospective monitoring evaluation. No sensitivity/specificity dataset or complete definitions of extraction and aggregation procedures are published. The [DOJ case overview](https://www.justice.gov/criminal/case/united-states-america-v-td-bank-us-holding-company) records the October 10 guilty pleas and summarizes related laundering networks; it is a related summary, not an independent corroborating study. The distinct [[TD Bank 2024 FinCEN order - Backlogs and monitoring gaps]] has broader findings with a different admission boundary.

