---
type: "source"
kind: "report"
title: "Microsoft Corporation — Form 10-K for fiscal 2026"
author: ["Microsoft Corporation"]
issued: "2026-07-29"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Microsoft Corporation — Form 10-K for fiscal 2026

**Provenance.** Primary Microsoft Corporation annual report for fiscal 2026, found through targeted searches and read from the original SEC filing’s helper text. Read the named accounting-policy and estimate passages; the unrelated financial/business sections were not substantively reviewed. Filing date is used as issued; fiscal year is in the title.

**Who is behind it.** Microsoft Corporation reports its own financial estimates in a public SEC filing. These are accountable corporate disclosures, but management chooses useful-life assumptions and benefits from changes in reported earnings. They are not independent measurements of physical GPU lifetimes.

## Facts

- Current policy includes "servers and network equipment, two to six years" (Note 1, Property and Equipment, p. 61). At June 30, 2026; original policy disclosure. ^f1
- Assets are "depreciated using the straight-line method over the shorter of the estimated useful life of the asset or the lease term" (same section). At June 30, 2026; original accounting method, not a physical retirement rule. ^f2

## Views

- Microsoft presents these lives as management estimates; the cited section does not assign particular GPU models to the endpoints or give confidence intervals. ^v1

## Summary

Microsoft’s FY2026 annual report gives the current accounting category as servers and network equipment with estimated useful lives of two to six years. Depreciation uses the straight-line method, with the lease term controlling if shorter. This is a necessary scope check on the widely repeated historical extension of server and network equipment from four to six years.

The range does not disclose how much of the fleet falls at each endpoint, which types of equipment get shorter lives, or where accelerators sit within the category. The filing consequently supports a current disclosed policy range, not a GPU-specific six-year survival estimate or a finding that Microsoft has newly shortened its broad policy. The [[Microsoft Form 10-K 2023 - Server and network useful lives]] is the direct source for the historical change.

Only the accounting-policy and relevant capital-investment passages were read in this pass. No generational inventory or permanent-retirement series was identified in those passages. The relation between this policy range and accelerator deployment ages requires operator asset records; it cannot be recovered by dividing accounting balances by depreciation expense.

## Key numbers

- The accounting years, dates and reporting impacts are in Facts above; each is tied to its category and reporting period. None is a measured chip survival rate.

## Methods and limits

Prospective accounting estimates and reported financial impacts. The quotations are from prose; no flattened balance-sheet column is used to infer accelerator counts. The reviewed passages contain no GPU-generational installed-stock census or observed distribution of permanent retirement ages.
