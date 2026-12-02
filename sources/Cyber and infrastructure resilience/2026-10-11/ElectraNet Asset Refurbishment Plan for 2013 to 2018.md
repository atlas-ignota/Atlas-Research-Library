---
type: source
kind: report
title: "ElectraNet Asset Refurbishment Plan for 2013 to 2018"
author: ["ElectraNet"]
issued: 2013
publisher: "Australian Energy Regulator"
link: "https://www.aer.gov.au/system/files/ElectraNet%20-%20Appendix%20Q%20-%20ElectraNet%20asset%20refurbishment%20plan%20for%202013%20to%202018.pdf"
report-number: "Revised Revenue Proposal, Appendix Q; Subs033"
accessed: 2026-10-11
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Supply and qualification of independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ElectraNet Asset Refurbishment Plan for 2013 to 2018

**Provenance.** Appendix to ElectraNet's January 2013 revised regulatory revenue proposal. Read battery-charger tables and project rationale; [main proposal](https://www.aer.gov.au/system/files/ElectraNet%20-%20Revised%20revenue%20proposal%202013-19%20-%2021.1.13.pdf) provides the dated edition.

**Who is behind it.** Australian transmission operator seeking regulated revenue. Primary scope and forecast evidence; the operator has an incentive to justify renewal expenditure.

## Facts
- Programme scope identifies "69 units now obsolete" (Table 6-19, p. 22). Original operator inventory statement, 2013, for Priority 1 charger replacement. ^f1
- Table 5-1 (p. 9) lists A$4,526,900 in 2011/12 dollars; scope is removal/replacement with a "conventional ElectraNet approved modern unit" (p. 23). Original forecast, not actual expenditure. ^f2
- Fulltext-pass check (claude-1, 2026-10-11):
  - The table prints "$", not "A$"; the 2011/12 basis comes only from the column heading "SAE ($11/12)".
  - The scope says chargers "have been separated into two separate categories; Priority 1 and Priority 2, based on condition assessment findings" (p. 23).
  - The document does not say that all 69 obsolete units fall in this project. The A$65,607 per-charger average below therefore assumes they do. ^f3

## Views
- ElectraNet recommends renewal on whole-life economics. Its discounted refurbishment amount is A$3.669 million NPV, distinct from programme capital expenditure (Table 6-21, p. 23). ^v1

## Summary
The appendix provides a concrete station-DC component renewal programme with a quantity and an explicit price basis. It compares maintenance and emergency replacement with planned conventional renewal. This is charger replacement, not a battery programme or a cyber-survivability design.

**Library calculation:** dividing the programme total by 69 gives approximately A$65,607 per charger. The operator does not present that arithmetic as a quoted unit price; it is a programme average and could conceal differing installations. Preserve the Australian currency and 2011/12 basis when using it.

**Library interpretation:** charger costs help expose the additional scope that an independent protection layer may require. They do not establish the incremental cost of isolation, backup battery capacity, dedicated fused circuits or prolonged blackout endurance. A charger whose ordinary replacement is justified by aging may still contain programmable settings or share other vulnerable dependencies.

This is a useful comparison for the station-DC portion of a bill of quantities. It should not be added mechanically to an unrelated relay price or converted into a US installed quote without project matching. The difference between nominal programme expenditure and discounted net present value is also material: using the latter as the purchase budget would change the comparison.

## Key numbers
- Cost basis: 2011/12 Australian dollars; forecast.
- A$3.669 million: discounted refurbishment NPV, not capital budget.

## Methods and limits
Operator asset-condition assessment and economic comparison. No actual invoices, US price conversion or cyber-independent circuit specification.
