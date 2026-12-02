---
type: "source"
kind: "report"
title: "Decision Notice: HSBC Bank plc"
author: ["Financial Conduct Authority"]
issued: "2021-12-14"
publisher: "Financial Conduct Authority"
link: "https://www.fca.org.uk/publication/decision-notices/hsbc-bank-plc.pdf"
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

# Decision Notice: HSBC Bank plc

**Provenance.** Original 57-page FCA Decision Notice, found in supervisory enforcement searches. Read summary, definitions, threshold/suppression and data-reconciliation sections, particularly pp. 1-8 and 27-31. This notice is dated December 14, 2021; it concerns UK monitoring over March 31, 2010-March 31, 2018, distinct from the US 2012 HSBC case.

**Who is behind it.** UK financial conduct regulator's settled enforcement account. The notice imposes GBP63,946,800 after an early-settlement discount (p. 1). Findings are regulatory findings, not a population audit with independently adjudicated crime labels.

## Facts

- Two key systems monitored "around 284.8m transactions per month" during the relevant period (paragraph 2.4, p. 2). Original regulator-reported scale, as of December 2021; not all transaction types or a count of alerts. ^f1
- By 2015 the UK CAMP system suppressed "67%" of generated alerts without subsequent review (paragraph 4.68, p. 27). Original enforcement finding as of December 2021; a suppression share, not a false-positive rate. ^f2
- An erroneous Wales retail-account suppression affected "89,000 alerts"; review subsequently required 1,780 SARs (paragraph 4.70, pp. 27-28). Rule discovered in 2011; original enforcement finding. SARs and alerts are different units, so the ratio is not a validated error rate. ^f3
- A separate lookback reviewed "100,000 alerts out of the 4.4m alerts" suppressed during 2008-2016 and produced 68 SARs (paragraph 4.79, p. 30). Original finding as of December 2021. It included all high-risk-customer suppressed alerts; the notice does not describe a simple random prevalence sample. ^f4
- Its definition of a false-positive alert specifies a "system/technical issue" causing an alert that should not have generated (Definitions, p. 6). The separate unproductive-alert definition covers validly generated alerts not escalated to a SAR (p. 8). Original definitions in the December 2021 notice; these categories differ from a convention calling every closed-without-SAR alert a false positive. ^f5

## Views

- FCA treats inadequate risk coverage, thresholds and data integrity as distinct monitoring weaknesses (paragraphs 2.5-2.7, pp. 2-3). Suppression needed assurance against missed suspicious activity; low queue volume did not supply it (paragraphs 4.68-4.81, pp. 27-30). ^v1

## Summary

The notice gives a supervisory account of how alerts can disappear after generation. CAMP suppressed two-thirds of UK alerts by 2015, and those suppressed alerts were not reviewed. A specific Wales rule hid 89,000 alerts, later requiring 1,780 SARs. The broader lookback drew 100,000 from 4.4 million suppressed alerts and produced 68 SARs. These describe different exercises and should not be pooled or extrapolated into criminal prevalence.

The record also makes definitions unusually explicit. It separates technically erroneous alerts from valid alerts that do not need reporting. This permits comparisons of monitoring statistics only after establishing which definition each source uses.

## Key numbers

- Relevant UK period: March 31, 2010-March 31, 2018 (p. 2).
- 67% suppressed by 2015 (p. 27); Wales: 89,000 alerts/1,780 later SARs (pp. 27-28).
- Broader 2008-2016 lookback: 100,000 of 4.4m alerts; 68 SARs (p. 30).

## Methods and limits

Retrospective settled enforcement findings, not a random bank-wide alert-quality study. Counts of alerts, reports, customer entries and crimes are not interchangeable; grouped alerts may feed one report.

No full text: [FCA legal terms](https://www.fca.org.uk/legal), clause 3.3, prohibit inclusion in "any public or private electronic retrieval system or service" without prior written permission. The document's p. 51 confidentiality condition is expressly conditional on nonpublication; FCA has published this notice, so that condition is not the reason for withholding reproduction.
