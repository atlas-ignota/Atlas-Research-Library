---
type: "source"
author: ["GE Vernova"]
publisher: "GE Vernova"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Mark VIeS – A SIL 2 and SIL 3 functional safety system for today’s connected world"
issued: "2024-01"
report-number: "GEA35421"
link: "https://www.gevernova.com/content/dam/gepower-new/global/en_US/downloads/gas-new-site/resources/reference/GEA35421-Mark-VIeS-Brochure-R2.pdf"
tier: 2
---

# Mark VIeS – A SIL 2 and SIL 3 functional safety system for today’s connected world

**Provenance.** Read official eight-page GE brochure; edition date from footer.

**Who is behind it.** Manufacturer marketing and architecture description; no independent cyber test.

## Facts

- GE offers a “stand-alone safety application” (p.3), including plant emergency shutdown and burner management (p.2). As of January 2024; original product claims. ^f1
- “The safety applications are developed in the ControlST” (p.5); “A realtime operating system executes this control logic” (p.6). Original implementation description. ^f2

## Views

- GE promotes controller locks, trusted hosts and network protections as cybersecurity features (pp.3–6). No quantified hostile-access assurance. ^v1

## Summary

Mark VIeS is a separate programmable safety-controller option for safety functions including burner management, not evidence that the main Mark VIe controller's ordinary software is the only trip layer. Its shared ControlST engineering environment and networked I/O leave engineering trust and deployment separation to be verified. It does not describe the final generator electrical-protection chain at an actual plant.

## Key numbers

- SIL2/SIL3 applications; these are safety classifications, not cyber-compromise probabilities.

## Methods and limits

Vendor brochure; no adoption census or adversarial protection validation.
