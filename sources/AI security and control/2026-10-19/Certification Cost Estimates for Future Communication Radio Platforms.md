---
type: source
kind: report
title: "Certification Cost Estimates for Future Communication Radio Platforms"
author: ["Rockwell Collins France"]
issued: 2009-01-29
publisher: "EUROCONTROL"
link: "https://www.eurocontrol.int/publication/certification-cost-estimates-future-communication-radio-platforms"
report-number: "D3, edition 1.1"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Cost and effort of high-assurance software development"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Certification Cost Estimates for Future Communication Radio Platforms

**Provenance.** Contractor report for EUROCONTROL; read [PDF](https://www.eurocontrol.int/archive_download/all/node/12821) §§5.5,7. Visually checked Table 4, printed p.27.

**Who is behind it.** Rockwell Collins France, an avionics supplier; practitioner estimates rather than disclosed project accounts. The report itself cautions about consultant HighRely's commercial interests (p.27 fn.12).

## Facts

- Table 4 gives DO-178B DAL A productivity of "3 SLOC / day" without experience and "12 SLOC / day" with experience; DAL D gives 25 and 65 respectively (p.27). Includes "documentation, production and validation"; C/Ada source instructions. Original contractor benchmarks, 2009; no sample or raw observations. ^f1
- Cover notice calls negotiated-price indications "indicative" (p.C-i). These are prospective platform cost estimates, not actual bills. Original qualification, 2009. ^f2

## Views

- Rockwell Collins warns (§7) that future technology and certification practices make cost projection uncertain. ^v1

## Summary

Useful historical per-line effort benchmarks with experience explicitly separated. For DAL A, reciprocals imply about 0.333 or 0.083 person-days/SLOC; these are derived labour ratios, not dollar prices. The report also repeats HighRely percentage premiums, explicitly warning about its consultancy interests. Those claims are not independent measurements or schedule overruns.

## Key numbers

- DAL A: 3 versus 12 SLOC/day (Table 4, ^f1).

## Methods and limits

Experience-based estimates; DO-178B, not DO-178C; no auditable dataset or fee/development split.
