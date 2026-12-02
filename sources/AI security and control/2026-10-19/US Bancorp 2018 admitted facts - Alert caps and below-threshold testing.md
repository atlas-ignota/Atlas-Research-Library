---
type: "source"
kind: "court-filing"
title: "United States v. U.S. Bancorp: Statement of Facts (incorporated in the Deferred Prosecution Agreement)"
author: ["United States Attorney's Office for the Southern District of New York","U.S. Bancorp"]
issued: "2018-02-15"
publisher: "United States Department of Justice"
link: "https://www.justice.gov/d9/press-releases/attachments/2018/02/15/u.s._v._us_bank_dpa_0.pdf"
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

# United States v. U.S. Bancorp: Statement of Facts (incorporated in the Deferred Prosecution Agreement)

**Provenance.** Original DOJ-hosted deferred prosecution agreement, found by following the earlier enforcement precedent described in TD's 2024 facts. Read the Statement of Facts overview and paragraphs 12-28, especially printed pp. 5-10 (physical PDF pp. 25-30). Retained the complete 29-page Statement of Facts; the agreement's initial twenty scanned pages are not reproduced.

**Who is behind it.** Prosecutors' account accepted by U.S. Bancorp in a deferred prosecution resolution, not a guilty plea or independently replicated monitoring study. The [dated DOJ announcement](https://www.justice.gov/usao-sdny/pr/manhattan-us-attorney-announces-criminal-charges-against-us-bancorp-violations-bank) supplies the February 15, 2018 publication context. The statement describes U.S. Bank National Association, the operating subsidiary.

## Facts

- The Security Blanket monthly review quota fell "from a high of 1,500 in 2004 to 500 by 2009" (Statement of Facts paragraph 16, printed p. 5). As admitted in the February 2018 resolution; original investigative finding. This is a configured review quota, not a measured decline in suspicious activity. ^f1
- A June 2013 wire report had "over 57,000 customers (some of which may be duplicates)" alerted, but "less than 100" received investigative review (paragraph 17, p. 6). Same admission; original finding. Units are customer entries, with explicitly possible duplication, not 57,000 distinct transactions or crimes. ^f2
- In February 2013 direct caps were replaced with "fixed score thresholds chosen to indirectly replicate the limit of 500 alerts"; monthly output remained about 500, ranging 380-610 (paragraph 21, p. 8). Same admission; original finding. Query caps persisted until 2014. ^f3
- A November 2011 internal report said below-threshold test SAR rates over the previous year "averaged between 30% - 80% for the 4 queries" tested (paragraph 23, p. 9). Same admission; original report of internal testing. The denominator is reviewed samples immediately below selected query thresholds, not all bank transactions, all alerts or independently confirmed criminal transactions. ^f4
- The bank "stopped conducting BTT altogether" around April 2012 (paragraph 24, p. 9); paragraph 25 attributes the decision to high below-threshold SAR rates that resource constraints prevented addressing. Same admission; original finding. BTT means below-threshold testing, not all monitoring. ^f5

## Views

- The stipulated account says managing monitoring around available staff and numerical caps missed suspicious activity, and describes explanations offered to regulators as concealing the resource-based caps (paragraphs 18-28, pp. 6-11). This is the resolution's admitted causal narrative, not a randomized comparison of staffing policies. ^v1

## Summary

This is a direct predecessor to the TD case for monitoring output constrained by staffing. U.S. Bank used both a statistical scoring component and rule-based queries. Rather than allowing output to reflect risk, it limited generated or reviewed alerts and reduced one monthly quota from 1,500 to 500 even as the bank grew. A wire report illustrates the subsequent human-review bottleneck: over 57,000 customer entries alerted in June 2013, fewer than 100 reviewed, with possible duplication in the initial count.

The account also distinguishes removing a formal cap from removing its operational effect. In February 2013 the bank replaced direct caps with fixed scores selected to reproduce roughly the same volume. The resulting 380-610 monthly alerts remained near the prior 500-alert limit.

Below-threshold testing was a separate assurance mechanism: investigators sampled activity just outside existing thresholds and assessed whether a SAR should be filed. For four tested queries the bank reported 30%-80% SAR conversion over the preceding year in November 2011. These selected marginal samples reveal missed report-worthy activity under those settings; they are neither a global false-negative rate nor a criminal true-positive rate. Testing ended around April 2012 rather than producing the increased review resources it implied were needed.

## Key numbers

- Monthly quota 1,500 in 2004 to 500 by 2009 (paragraph 16, p. 5).
- June 2013 wire alert entries: over 57,000 customers, potentially duplicated; fewer than 100 reviewed (paragraph 17, p. 6).
- Four selected queries' below-threshold SAR conversion: 30%-80%, reported November 2011 for the past year (paragraph 23, p. 9).

## Methods and limits

Admitted enforcement reconstruction based on bank records and witnesses. The underlying testing samples and sample sizes for the 30%-80% range are not published in the passage. The document supports a monitoring-capacity failure, not an industry-wide false-positive estimate. No later dismissal or remediation outcome was checked in this reading.

