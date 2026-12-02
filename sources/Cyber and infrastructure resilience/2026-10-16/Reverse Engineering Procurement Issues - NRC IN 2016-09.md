---
type: "source"
kind: "report"
title: "Recent Issues Identified When Using Reverse Engineering Techniques in the Procurement of Safety-Related Components"
author: ["U.S. Nuclear Regulatory Commission"]
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML1607/ML16075A285.pdf"
issued: "2016-07-15"
report-number: "IN 2016-09; ML16075A285"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Supply and qualification of independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
license: "U.S. government work"
status: "unreviewed"
standing: "noncanonical"
---

# Recent Issues Identified When Using Reverse Engineering Techniques in the Procurement of Safety-Related Components

**Provenance.** Read complete four-page NRC information notice, July 15, 2016, plus retained administrative routing sheet; 7b6e3344ad5742c1.txt. Referenced individual inspection reports were not independently read. Full text: Reverse Engineering Procurement Issues - NRC IN 2016-09 - Full text.

**Who is behind it.** U.S. regulator summarizing its inspections and operating experience; authoritative account of identified deficiencies, not an estimate of all replacement-component failure rates.

## Facts
- Callaway reverse-engineered Modutronics cards used undersized rectifier bridges: "two of the circuit cards failed in service" (p. 2), making auxiliary-feedwater valves inoperable. NRC inspection account; underlying inspection report ML16013A021 not read. As of July 2016. ^f1
- NRC warns "physical examination alone is typically not sufficient" (p. 4) to recover functional requirements. Original regulator lesson, July 2016. ^f2

## Views
- NRC urges understanding intended application, interfaces, environmental conditions and responsibilities before accepting replacements (pp. 2–4). Its notice requires no specific action or response. ^v1

## Summary
The notice documents cases in which component geometry or apparent similarity was mistaken for design equivalence. A reverse-engineered controller card that worked in a limited test did not necessarily have adequate electrical margins or qualification for the full range of plant service. Other examples involved seismic/design verification of accumulator assemblies.

The remedy is engineering control over recovered requirements, substitutions and verification. The licensee and supplier need a clear division of responsibility, complete plant-interface information, and analysis or testing covering intended life and normal and accident conditions. This is an actual adverse operating-experience counterweight to supplier success stories.

Independent protection layer, the analogy is narrow but important: a replacement relay's shape, contact rating or fixed settings do not by themselves demonstrate preserved function, software independence or immunity to an upstream bypass. Those properties must be specified and checked. The notice does not show reverse engineering is generally infeasible; it shows failures when the process omitted requirements.

## Key numbers
- Two failed cards at Callaway: p. 2. Not a denominator-based failure rate.

## Methods and limits
Selected inspection examples, not a representative survey. Event details come through NRC's notice, with underlying inspection record explicitly unread.
