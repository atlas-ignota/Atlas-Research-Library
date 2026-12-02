---
type: source
kind: report
title: "2025 Data Breach Investigations Report"
author: ["Verizon"]
issued: 2025
publisher: "Verizon"
link: "https://www.verizon.com/business/resources/reports/2025-dbir-data-breach-investigations-report.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2025 Data Breach Investigations Report

**Provenance.** Primary report found through official-domain discovery-method searches. Read introduction p.5, discovery analysis p.36 and methodology pp.106–108; rendered p.36 and verified chart labels visually. The separate [[VERIS schema - Discovery and Response timeline fields]] is schema documentation, not this report.

**Who is behind it.** Verizon's threat research team aggregates its own consulting cases, contributor cases and public disclosures. Commercial security interest; multi-source observational data, not vendors testing their own detection products. A convenience sample conditioned on cases known to contributors.

## Facts

- Discovery-method records are dominated by actor disclosure, "96%" (p.36). The report explains that ransomware victim portals are a major information source. This describes the collected discovery-method data, not a representative victim-first-discovery rate. Original Verizon aggregate for the 2025 report. ^f1
- Figure 40 explicitly excludes actor-disclosed cases, "n=204" (p.36). Visually checked shares: Other 28%; Infrastructure monitoring 18%; Reported by employee 14%; Customer 10%; Antivirus 9%; Log review 8%; Law enforcement 7%; Security researcher 7%. Rounded shares total 101%. Other cannot be assigned to internal detection from this chart. Original conditional aggregate. ^f2
- Figure 42's median for non-actor-disclosed cases is "24 days" for 2024 versus "30 days" for 2022; sample sizes are 248 and 93 (p.36, visually checked). These are different denominators from Figure 40's discovery-method subset. Original aggregate; dwell before discovery, not containment. ^f3
- Unknown fields are "unmeasured" and excluded from sample sizes (p.107). The full corpus contains 22,052 incidents and 12,195 confirmed breaches, not 204 monitoring trials (p.5). Original methodological disclosure. ^f4

## Views

- Verizon judges the apparent Figure 41 timeline trend statistically too close to support a clear claim, and acknowledges convenience sampling, undiscovered breaches, public-disclosure bias and ransomware overrepresentation (pp.36,108). ^v1

## Summary

This is useful evidence about how investigated breaches become known, with unusually explicit warnings about the sample. Ransomware disclosure dominates the discovery-method records partly because victim portals supply accessible data. Once those cases are excluded, the chart mixes technical monitoring, employee reporting, outsiders and an unresolved Other category.

The 204-case chart therefore cannot supply a population-wide share of intrusions found by the victim. It also differs from the 248 cases used for the newer dwell estimate. Unknown fields are excluded separately, and no failed or indefinitely unseen attacks form a denominator. The section contains no per-technique recall, alert-review rate or complete-containment timing. Its comparisons should retain these selection conditions rather than be merged with Mandiant's differently sourced consulting cases.

## Key numbers

- Discovery-method subset excluding actor disclosures: 204; infrastructure monitoring 18%, antivirus 9%, log review 8%, employee reporting 14% (Figure 40).
- Dwell subset: 248 in 2024 versus 93 in 2022; medians 24 versus 30 days (Figure 42).

## Methods and limits

Different field-known subsets; rounded percentages; convenience sampling. Analytical collection period November 1, 2023–October 31, 2024 (p.107). Discovery can involve employees and outsiders; it is not automatic-monitor recall. No total internal share is derived from Figure 40 because Other is unresolved.
