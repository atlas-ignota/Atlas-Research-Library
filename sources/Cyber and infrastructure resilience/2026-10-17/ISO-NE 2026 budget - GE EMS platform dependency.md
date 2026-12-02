---
type: "source"
kind: "report"
title: "ISO New England Inc., Filing of 2026 Capital Budget and Revised Tariff Sheets for Recovery of 2026 Administrative Costs"
author: ["ISO New England Inc."]
issued: "2025-10-15"
publisher: "ISO New England; Federal Energy Regulatory Commission filing"
link: "https://www.iso-ne.com/static-assets/documents/100028/iso_2026_capital_budget.pdf"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid control-system suppliers, deployments and market evidence"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ISO-NE 2026 budget: GE EMS platform dependency

**Provenance.** Operator's October 15, 2025 budget filing; read printed p.35, project 13, and neighboring market-platform discussion. Found through operator procurement searches.

**Who is behind it.** The grid/market operator describing its own installed systems to support a funding request; primary deployment evidence, not an independent security assessment.

## Facts

- ISO-NE says its EMS "relies on GE’s suite of Energy Management Platform" applications (p.35, §13). Original operator statement as of October 2025; this identifies one entity's software dependency, not a count of its centres. ^f1
- EMP 3.5 was released "in the third quarter of 2025"; the proposed upgrade's target is "September 2027" (p.35, §13). Original release account and separate future completion target; not evidence that the upgrade is already installed. ^f2

## Views

- ISO-NE says customizations must be ported to the new platform to maintain vendor support; this makes an upgrade substantial work (p.35). No measured emergency cross-vendor migration time is supplied. ^v1

## Summary

A recent operator record explicitly identifies GE as EMS platform supplier. The filing separately discusses GE market applications, avoiding inference from market software alone. Its upgrade plan establishes intended continued dependence, while customized deployments may differ from stock versions.

## Key numbers

Q3 2025 release and September 2027 upgrade target: f2. No national market share calculated.

## Methods and limits

Self-reported installed platform and budget plan; no full control-centre inventory, product build numbers, vulnerability mapping or primary/backup software-independence test.
