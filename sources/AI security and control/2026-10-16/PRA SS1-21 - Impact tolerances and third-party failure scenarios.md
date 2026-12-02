---
type: source
kind: report
title: "SS1/21: Operational resilience: Impact tolerances for important business services"
author: ["Prudential Regulation Authority"]
issued: 2022-03-11
publisher: "Bank of England"
link: "https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2021/ss121-march-22.pdf"
report-number: "SS1/21, March 2022 edition"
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

# SS1/21: Operational resilience: Impact tolerances for important business services

**Provenance.** Read Chapters 3–6 in the official March 2022 update on 2026-10-16; [official version page](https://www.bankofengland.co.uk/prudential-regulation/publication/2021/march/operational-resilience-impact-tolerances-for-important-business-services-ss) identifies publication 11 March 2022 and effectiveness 31 March 2022. Original March 2021 edition is superseded.

**Who is behind it.** UK prudential supervisor explaining operational-resilience rules. It addresses safety/soundness, policyholder protection and relevant financial stability; FCA consumer/market objectives can require a separate tolerance. Examples are illustrations, not observed firm performance.

## Facts

- An impact tolerance must "include a time-based metric" (§3.6); it describes maximum tolerable disruption, including peak conditions (§3.9). It is set assuming disruption occurs, without considering its cause/probability (§3.5). As of current text read 2026-10-16; original supervisory explanation. ^f1
- Resource requirements can include "recovery time objectives, and recovery point objectives" (§3.14), which must support service delivery within the impact tolerance. Same as-of date; original. A service-level harm limit is not simply the supplier's restoration target. ^f2
- Firms should remain within tolerances "irrespective of whether or not they use third parties" (§4.5); they retain responsibility when a third party causes a breach (§5.7). Same as-of date; original expectations. ^f3
- Scenario testing can include "paper-based assessments, simulations, or livesystems testing" (§6.6, first bullet, extraction's word form). It must cover resource integrity as well as availability; §6.8 addresses the entire service chain. Same as-of date; original expectations. ^f4
- Firms should test scenarios where they anticipate exceeding tolerance and "explain their reasoning to supervisors" (§6.12). §6.10 recognises limits beyond severe/plausible disruption; §§3.15–3.16 allow that suspension can be preferable when integrity is uncertain. Same as-of date; original expectations. This is not a promise to restore every service at any cost. ^f5

## Views

- **Library inference:** a useful model-fallback standard would specify the external service and allowable harm, then test whether a substitute preserves data integrity and service quality as well as uptime. Merely routing requests to a second model does not establish this outcome. ^v1

## Summary

The UK framework starts with an important business service delivered to an external user, then asks how much disruption can occur before prudential harm becomes intolerable. Time is mandatory; volume, value or capacity can supplement it. Mapping identifies the people, processes, technology, information and facilities that make the service possible, including third parties and subcontractors.

This turns supplier resilience into a firm's responsibility for a delivered outcome. The firm must examine dependency failure even when it has outsourced the technology, and its recovery arrangements should fit the important service's tolerance. The statement distinguishes that tolerance from component-level recovery requirements: recovery objectives are inputs to meeting the service standard.

The testing provision supports a range of methods and calls for more sophistication over time. It does not mean each annual exercise is a live production migration. It also requires consideration of integrity, accepts that some extreme circumstances exceed what it is proportionate to prepare for, and expects the firm to understand and explain those failure boundaries. Reinstating a service with unreliable underlying data can be more harmful than suspension.

For AI withdrawal, this suggests evaluating the whole consequential service with a degraded substitute, rather than testing only transport compatibility. It leaves an empirical gap: this statement contains no named cross-provider switch, measured manual fallback, or evidence that a model substitution met an important service's tolerance.

## Key numbers

- 31 March 2025: deadline for remaining within tolerances after the implementation transition (§4.14); not a provider-switch time limit.
- No common numerical tolerance is imposed in the cited provisions; illustrative hours/days are examples.

## Methods and limits

- Primary supervisory-policy reading. Regulatory statements about what must be tested are kept separate from actual exercise outcomes.
