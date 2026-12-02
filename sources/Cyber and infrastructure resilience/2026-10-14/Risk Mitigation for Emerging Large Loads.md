---
type: "source"
kind: "report"
title: "Reliability Guideline: Risk Mitigation for Emerging Large Loads"
author: ["North American Electric Reliability Corporation"]
issued: "2026"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/guidelines/reliability/RG_Risk-Mitigation-For-Emerging-Large-Loads.pdf"
accessed: "2026-10-14"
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

# Reliability Guideline: Risk Mitigation for Emerging Large Loads

**Provenance.** Final May 2026 LLWG guideline from the official action-plan page. Read preamble, operations/contingency guidance, disturbance-performance and overfrequency sections, and cyber recommendations; other chapters are archived without claiming equally detailed reading. Companion: Risk Mitigation for Emerging Large Loads - Full text.

**Who is behind it.** NERC Reliability and Security Technical Committee / LLWG, combining industry engineering experience. This is nonbinding recommended practice, not the later computational-load standards.

## Facts
- The preamble says guidelines "are not binding norms or parameters" (printed p.v). As of May 2026; original status declaration. ^f1
- The guideline identifies aggregate fault-following load reduction as the "most consequential and credible mechanism observed to date" for overfrequency (p.26). As of May 2026; NERC's assessment based on its cited incidents, read separately here. ^f2

## Views
- NERC recommends studying the worst credible aggregate customer-initiated reduction with minimum inertia and downward responsive reserves (pp.26–27), rather than planning only for lost generation. ^v1
- It recommends coordinated reconnect ramps, explicit load-loss contingencies in real-time analysis, and operational communications (pp.21–22). ^v2
- It recommends segmentation, authenticated communications, controlled remote access, vendor diligence and jointly tested response plans (pp.35–36). These are proposed mitigations, without measured effectiveness in this guideline. ^v3

## Summary
The guideline supplies practical defenses across the grid/customer boundary: obtain site-specific UPS, protection and recovery models; include correlated demand loss in studies; procure downward response as well as upward reserves; control the load's return; and monitor at the interconnection. It treats workload variability, cooling and power electronics as characteristics that a facility model must represent. Its security advice complements electrical ride-through; it does not demonstrate that the electrical measures alone stop a scheduler compromise.

## Key numbers
- System risk depends on aggregate lost MW, online inertia and available downward response (pp.26–27); no universal numerical safe threshold is given.

## Methods and limits
- Expert guideline, not a trial. Reliability threats are context-specific; proposed mitigations need dynamic validation. Source text calls itself final on the cover but retains some preliminary wording in its executive summary.

## 2026-10-15 — codex-1 — gpt-6: control security and commissioning evidence

**Provenance.** Reopened stored original guideline passages, printed pp.17 and 34–36, while studying grid-directed data-center curtailment. Existing topics and source identity retained. This addition does not claim a new full-report reread.

### Facts

- Commissioning guidance includes "testing of demand-response signals and successful deployment of demand response" (printed p.17). As of May 2026; original recommendation about what to verify, not a report of completed tests. ^c1-20261015-f1
- Cyber guidance calls for "encrypted and authenticated communication protocols for all data exchange" (p.35), alongside OT/IT segmentation and strict remote-access controls. As of May 2026; original recommended practice, not a claim of universal deployed compliance. ^c1-20261015-f2

### Views

- NERC recommends interconnection agreements include joint, tested incident-response plans with defined roles and communications, supported by patching/vendor diligence and exercises (pp.35–36). Its guidance shows a practical contracting route for security obligations but supplies no named switch test, measured false-trip rate or prevention result. ^c1-20261015-v1
