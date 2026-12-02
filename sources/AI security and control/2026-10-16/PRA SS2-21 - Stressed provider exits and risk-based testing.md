---
type: source
kind: report
title: "SS2/21: Outsourcing and third party risk management"
author: ["Prudential Regulation Authority"]
issued: 2024-11-15
publisher: "Bank of England"
link: "https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2024/ss221-november-2024-update.pdf"
report-number: "SS2/21, November 2024 edition"
accessed: 2026-10-16
tier: 1
areas: ["AI security and control"]
topics: ["Third-party service exits and continuity of customer state"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SS2/21: Outsourcing and third party risk management

**Provenance.** Read Chapter 10 and Table 9 of the official November 2024 edition on 2026-10-16. The [version page](https://www.bankofengland.co.uk/prudential-regulation/publication/2021/march/outsourcing-and-third-party-risk-management-ss) labels this current, effective 31 December 2024; its March 2026 edition is future, effective 18 March 2027. Both are versions of this work, not separate notes.

**Who is behind it.** PRA supervisory expectations for regulated firms, complementing operational-resilience rules and implementing/expanding EBA guidance. Its historical insurance example is a regulator's own account; it does not name firms or disclose underlying test reports.

## Facts

- Every material outsourcing arrangement should have a maintained and tested continuity plan and "documented exit strategy", distinguishing stressed provider failure/insolvency from planned commercial exits (§10.1, p. 32). As of current edition read 2026-10-16; original expectations. ^f1
- Stressed exit is a "last resort risk mitigation strategy" when other continuity measures cannot manage disruption (§10.11, p. 34). The desired result is delivery of important business services within impact tolerances (§10.2); no single cloud-resilience option is prescribed (§§10.5–10.6). Same as-of date; original expectations. ^f2
- Success should use measurable "costs, functionality, time" and impact tolerances (§10.23, p. 36). Plans start before outsourcing and estimate cost, resources/time, priority data and triggers (§10.17, p. 35). Same as-of date; original expectations. ^f3
- Firms should test "on a risk-based approach" (§10.19, p. 35) and take "reasonable steps to test exit plans" (§10.24, p. 36), particularly stressed exits. The latter permits a backup-data consistency/reconciliation focus for a firm holding external cloud backups. Same as-of date; original expectations; not a uniform full-migration mandate. ^f4
- PRA says its 2019 thematic review of outsourced insurance policy administration found good practice including "Evidence that key assumptions made in the assessments have been tested" (Table 9, pp. 36–37). Assessments cover substitutability, alternative suppliers, cost/resources and time. As of review reported in this edition; PRA's original account of its review. This is evidence of reviewed assumption testing, not a published supervisor-run migration result. ^f5
- Temporary continuity measures can include "contractual or escrow arrangements" (§10.16, p. 35), and viable stressed exits include insourcing or alternate/backup suppliers (§10.13). As of current edition; original expectations. No tested manual fallback for a named service is supplied. ^f6

## Views

- **Library inference:** assess emergency continuity and durable exit separately. A service can need an immediate temporary fallback even if a full provider migration takes much longer; PRA's framing explicitly makes exit the last resort after continuity options. ^v1

## Summary

SS2/21 is unusually explicit about the difference between leaving a provider voluntarily and leaving because it has failed. Planning begins before the contract becomes a material dependency. A firm's plan should identify available skills, assets, data, money, timing, accountability and activation indicators. The target is continued delivery of the important business service, rather than adherence to a preferred technical architecture.

Testing is risk based and proportionate. The document asks firms to test stressed plans as soon as practicable, integrate this with operational-resilience scenario testing where appropriate, and use lessons to update plans. It also recognises the operational risks of testing itself. Its backup-data example illustrates why a statement that a plan is tested is not enough to infer a complete workload transfer: some relevant testing can concern only data consistency.

Table 9 provides actual supervisory-review evidence. PRA examined insurers' contingency arrangements in 2019 and cites tested key assumptions among observed good practice, together with named responsible teams, senior approval, step-in/TUPE/data access provisions, and estimates of alternative capacity, time and resources. It does not identify a firm, describe a live test's method or publish migration duration and service outcomes. It should therefore be classified as review of planning and some assumption-test evidence, not a demonstrated supervisor-observed exit.

## Key numbers

- 2019: historical thematic-review year in Table 9, not the date of a publicly documented live exit.
- 18 March 2027: effective date of the future March 2026 revision on the official version page; current note uses November 2024.

## Methods and limits

- Normative supervisory statement plus anonymised historical examples; no denominator, success rate or measured exit duration.
- Not all supplier arrangements are outsourcing; relevant non-outsourcing dependencies still enter operational-resilience assessment.
