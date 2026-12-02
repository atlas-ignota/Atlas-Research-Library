---
type: "source"
kind: "legislation"
title: "PJM Interconnection, L.L.C., et al. — Order on Rehearing, Clarification, Compliance Filing, and Paper Hearing"
author: ["Federal Energy Regulatory Commission"]
issued: "2026-06-18"
publisher: "FERC"
link: "https://www.ferc.gov/sites/default/files/2026-06/EL25-49-002_0.pdf"
report-number: "195 FERC ¶61,209; EL25-49-002 et al."
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PJM Interconnection, L.L.C., et al. — Order on Rehearing, Clarification, Compliance Filing, and Paper Hearing

**Provenance.** Original 278-page FERC order; opening disposition and relevant control/curtailment determinations around printed pp.227–246 read, plus targeted implementation discussion. Full order archived for citation context; not every other rate/legal dispute was freshly read.

**Who is behind it.** Federal electricity regulator deciding PJM tariff requirements after a paper hearing. Parties include utilities, developers, generators and the market monitor with conflicting commercial interests. The order distinguishes party proposals from commission determinations.

## Facts

- FERC approves curtailing Interim NITS and Non-Firm Contract Demand ahead of firm services and before pre-emergency demand response: "prior to deployment of its Pre-Emergency Load Response Program" (pp.244–246). Firm Contract Demand is comparable to NITS. As of June 18, 2026; original commission determination. ^f1
- The commission permits specific implementation details to reside in "manuals and individual service agreements" rather than putting every trigger and enforcement step in the tariff (p.245). As of order; original legal determination, not a fixed five-minute response rule. ^f2
- It orders additional telemetry, data-exchange, metering and control-related tariff detail because PJM's proposal is insufficiently developed (pp.240–241): "sufficient detail" is lacking. As of order; original finding, not evidence of a completed system. ^f3
- A second failure to follow a curtailment/load-shed directive terminates the affected service agreement (pp.230–231): "after the second instance". The eligible customer can still use other compliant agreements. As of order; original replacement-rate determination. ^f4
- Separately, first control/protection misoperation can cause suspension "up to 120 days"; second misoperation terminates the agreement (pp.233–234). This first-event suspension should not be described as the generic penalty for first refusal to curtail. As of order; original determination. ^f5

## Views

- FERC accepts strong operational consequences because monetary penalties alone do not ensure that a load will actually limit withdrawals; it narrows PJM's proposed customer-wide disqualification to the affected agreement (pp.230–234). ^v1
- Transmission owners warn that unintended automatic-scheme operation could shed nearby loads as well as the intended co-located load (p.248, explicitly their position, not an observed event). This is a design-risk argument, not an attack report. ^v2

## Summary

The order establishes a federal tariff framework for loads willing to limit grid withdrawals in exchange for transmission-service alternatives. Its curtailment hierarchy matters more than a generic statement that PJM can shut a data center off. Interim NITS and non-firm contract-demand service are interruptible ahead of firm service and pre-emergency demand response, while firm contract-demand service receives the same curtailment treatment as ordinary NITS. Detailed triggers, sequencing and enforcement may be placed in manuals and customer agreements.

FERC treats the customer's ability to obey withdrawal limits as foundational. It adopts serious consequences for repeated noncompliance, but narrows the scope of sanctions. A second refusal to follow curtailment or load-shed instructions ends the relevant agreement; it does not automatically disqualify the customer under every other agreement. A separate track addresses control or protection equipment misoperation, permitting a first-event suspension for investigation and termination after recurrence. Conflating these tracks produces a misleading description of enforcement.

The order also exposes unfinished engineering. FERC requires more adequate telemetry, metering and data-exchange provisions and further clarification of priority among non-firm services. It leaves implementation details flexible rather than creating one universal remote-control pathway or response time. Utility warnings about unintended nearby load shedding show why this control layer deserves scrutiny, but do not establish that such a failure or attack has occurred.

This note records what FERC required in June. It does not verify that every subsequent compliance tariff was accepted or that all new services were operational by October 15. A claimed five-minute universal duty would need the actual effective tariff/manual/agreement, which was not established here.

## Key numbers

- Second curtailment refusal: affected agreement terminated; first protection/control misoperation: up to 120-day suspension; second misoperation: termination (pp.230–234, f4/f5).
- Several remedial compliance filings due within 60 days; these filing deadlines are not load-response clocks (pp.233/241/246).

## Methods and limits

Selected substantive determinations read, with proposals/comments distinguished from holdings. Subsequent August compliance filings and acceptance/effective status remain a follow-up; no completed switching test, deployment or attack is documented by this order.
