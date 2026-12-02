---
type: "source"
author: ["Forescout Vedere Labs"]
publisher: "Forescout"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "OT ICEFALL: The legacy of “insecure by design” and its implications for certifications and risk management"
issued: "2022"
report-number: "Edition 01_10, includes November addendum"
link: "https://www.forescout.com/resources/ot-icefall-report/"
tier: 2
---

# OT ICEFALL: The legacy of “insecure by design” and its implications for certifications and risk management

**Provenance.** Original report read through a [PDF mirror](https://www.thestack.technology/content/files/resources/ot-icefall-report.pdf); separate from the library's later Concluding OT:ICEFALL work. No full text archived; detailed credential material omitted.

**Who is behind it.** Original Vedere Labs vulnerability research; Forescout sells monitoring/segmentation products.

## Facts

- The core study reports “56 vulnerabilities affecting devices from 10 operational technology (OT) vendors” (Executive Summary, p.3). As of the 2022 core report; original research, not a plant-incident count. ^f1
- “None of the systems analyzed support logic signing” (Main Findings, p.5). Original studied-system result, not a claim about every OT product. ^f2

## Views

- A wind-generation scenario proposes pivoting into Ovation controls and potentially disabling integrated overspeed protection (§4.2, pp.29–31). Conditional attack analysis; no demonstrated damaged turbine. ^v1

## Summary

Hardware, firmware, software and traffic analysis identifies authentication and update-trust failures. Ovation appears in the findings; its CISA advisory is overlapping evidence. The report's hypothetical process effects must be distinguished from tested vulnerabilities and from dedicated protection-module architecture.

## Key numbers

- Core study: 56 vulnerabilities, 10 vendors (p.3).

## Methods and limits

Extracted tables misalign some product/CVE rows; no specific SIS-node firmware attribution is taken from them. Safety-chain survivability was not tested.
