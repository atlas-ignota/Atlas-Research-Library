---
type: source
kind: legislation
title: "Regulation S-P: Privacy of Consumer Financial Information and Safeguarding Customer Information"
author: ["U.S. Securities and Exchange Commission"]
issued: 2024
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/rules/final/2024/34-100155.pdf"
report-number: "34-100155; IA-6604; IC-35193"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Detection to verified stop in AI agent incidents","Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Regulation S-P: Privacy of Consumer Financial Information and Safeguarding Customer Information

**Provenance.** SEC final rule; retained for its economic analysis of breach timing, not as a comprehensive legal digest. A delegated reader found the statistic; parent read pp.225–228 and footnotes 782/788–789. [Federal Register publication](https://www.govinfo.gov/content/pkg/FR-2024-06-03/pdf/FR-2024-06-03.pdf), June 3, 2024, is another version of this rule.

**Who is behind it.** Federal securities regulator interpreting state mandatory breach notices for a notification-policy analysis. Independent of security-service sales; the underlying dates remain notifying entities' reports, not independently instrumented shutdown tests.

## Facts

- SEC reports Washington fiscal-year-2022 breaches contained in “7.6 days on average” (p.227). Original SEC analysis of [Washington Attorney General data](https://www.atg.wa.gov/data-breach-live-statistics), not new incident telemetry. ^f1
- The field DaysToContainBreach measures time to “end the exposure of consumer data, after discovering the breach” (p.227, footnote 788). Original state definition quoted by SEC; it concerns post-discovery exposure, not full recovery or every running workload. ^f2

## Views

- SEC identifies ambiguity in containment definitions because IBM's restoration-oriented measure is much longer (pp.227–228; footnote 789). Its reasoning is semantic and methodological, not evidence that one organization responds faster. ^v1

## Summary

The regulator supplies a post-discovery measure with a clearly stated endpoint. This is a better comparator for ending an exposed-data incident than a compromise-to-discovery statistic. However, it does not answer how long an unauthorized compute job continues after its owner receives an alert. Data exposure can end through access restriction while other attacker footholds remain.

The main contribution is independent confirmation that containment figures can refer to materially different events. A response estimate should carry its start event, endpoint and source of timestamps alongside the number. A state filing records an entity's account of an incident; it is stronger attribution than an unspecified vendor claim, while still falling short of a controlled, observable termination test.

The cited average cannot produce a tail bound. Without the timing denominator, distribution, unresolved cases and treatment of missing or same-day reports, it cannot establish a P90 or the probability that an incident remains active beyond a chosen deadline. Nor should another nearby denominator be borrowed: the rule separately analyzes breach notification timing.

A useful next step would be a reproducible analysis of the frozen state records, preserving the field definitions and missingness. For compute strategy, that should be complemented by a dataset whose containment event specifically ends unauthorized execution and tests whether new identities or workloads permit its return.

## Key numbers

- p.227: mean 7.6 days, post-discovery to consumer-data exposure ending (^f1–^f2).
- Footnote 789: IBM's 2022 comparator is 70 days, including eventual service restoration; SEC repeats that study, which this lane did not independently read.

## Methods and limits

Public mandatory notices; the relevant passage omits containment sample size, percentiles, maximum and zero/missing-value handling. Nearby 121 complete date pairs concern notification, not containment. The 2022 Washington annual report and SEC's notice analyses use different windows; do not combine their denominators. No verified process-stop endpoint.
