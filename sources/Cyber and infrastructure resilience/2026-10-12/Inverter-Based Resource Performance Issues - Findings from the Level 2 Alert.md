---
type: source
kind: report
title: "Inverter-Based Resource Performance Issues Report: Findings from the Level 2 Alert"
author: ["North American Electric Reliability Corporation"]
issued: 2023-11
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/reports/white-papers/nerc_inverter-based_resource_performance_issues_public_report_2023.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Near-miss and incident sharing among infrastructure operators","Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Inverter-Based Resource Performance Issues Report

**Provenance.** NERC's original assessment of March 2023 Level 2 alert submissions. Read cover, purpose, executive findings, Chapters 1–2's response/data-quality discussion and capability-settings table with a parallel reader. Underlying confidential worksheets were not read. On 2026-10-12 the full-text pass checked f1–f3, v1 and the Key numbers against the PDF (17 pages); all quotes and locations match. Two clarifications: the printed page numbers restart at 1 in Chapter 2, so Table 2.1's "Chapter 2, p.4" is PDF p.11; and the 6,751-entry total in f3 is the sum of the table's Yes and No totals, not a printed figure. Full text: Inverter-Based Resource Performance Issues - Findings from the Level 2 Alert - Full text.

**Who is behind it.** NERC analyzes data submitted by Generator Owners (GOs), sometimes assembled by manufacturers and consultants. NERC has relevant oversight/technical expertise; it also advocates strengthened performance and modeling requirements. Self-reported and misunderstood technical data are explicit limitations.

## Facts

- After an extension, NERC received "1,149 responses" and reported a "97% response rate" (Chapter 1, p.1). As of July 31, 2023; original administrative count. Footnote 7 says the precise response rate is difficult because some non-required entities responded. ^f1
- Approximately "5,200 MW" had voltage/frequency protection inside the no-trip zone (Summary, p.iv). As of the 2023 submitted data; original assessment, not a national cyber-exposure measure. ^f2
- Table 2.1 totals 2,191 of 6,751 reported protection entries based on equipment capability: "32.45%" (Chapter 2, p.4). Original response analysis; entries are not distinct plants. ^f3

## Views

- NERC concludes earlier voluntary recommendations "are not being implemented" (Summary, p.iv). It reasons from equipment settings and recurring disturbance findings, while acknowledging technical-data errors. No confidence interval or causal effect of the alert is estimated. ^v1

## Summary

This source separates an information-return success from technical uptake. NERC obtained a high response after extending its deadline, yet the returned settings still showed substantial divergence from prior guidance. A recipient can therefore comply with a reporting request without having implemented an effective equipment change.

The result is broader than a single incident narrative, but not a clean population estimate. Response denominators are imperfect, owners sometimes depend on manufacturers for facility information, and complete-looking worksheets can contain erroneous answers. The technical-entry percentage must not be restated as the percentage of operators who ignored all recommendations. It measures a specific protection-setting question across reported entries.

The useful design lesson is to separate submission, understanding, authority to act, deployment and verification. A pilot that measures only responses or membership may overlook missing records, supplier dependence or changes limited by equipment capability.

The report supports the claim that dissemination alone can be insufficient. It does not establish that the recommendations had no benefits, or that mandatory standards would necessarily produce better results. Subsequent standards, utility actions and future disturbance performance need their own evidence. This case concerns inverter ride-through rather than hostile cyber activity; its value is in the learning and implementation mechanism, not a measured AI-threat result.

## Key numbers

- June 26: 15 worksheets from 13 entities, approximately 6% response; July 31: 1,149 alert responses, approximately 97% (p.1; f1). These are different administrative measures and imprecise denominators.
- 217 entities reported owning at least one relevant solar facility; all but three submitted a worksheet by the extended deadline (p.1).
- About 5,200 MW of BES IBRs have voltage and frequency protection settings inside the PRC-024 "no trip zone" (Summary, p.iv; f2).
- Equipment-capability-based protection: 2,191 yes and 4,560 no, total 6,751 entries, 32.45% yes (Table 2.1, p.4; f3).

## Methods and limits

Required alert responses plus owner-supplied technical worksheets, assessed against known event records and capabilities. Self-report error, non-required respondents and heterogeneous equipment; no experimental evaluation of sharing. Approximately 5,200 MW is a protection-settings risk estimate, not observed load shed.
