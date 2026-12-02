---
type: "source"
kind: "report"
title: "CoreWeave, Inc. — Form 10-K for fiscal 2025"
author: ["CoreWeave, Inc."]
issued: "2026-03-02"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/1769628/000176962826000104/crwv-20251231.htm"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CoreWeave, Inc. — Form 10-K for fiscal 2025

**Provenance.** Primary CoreWeave, Inc. annual report for fiscal 2025, found through targeted searches and read from the original SEC filing’s helper text. Read the named accounting-policy and estimate passages; the unrelated financial/business sections were not substantively reviewed. Filing date is used as issued; fiscal year is in the title.

**Who is behind it.** CoreWeave, Inc. reports its own financial estimates in a public SEC filing. These are accountable corporate disclosures, but management chooses useful-life assumptions and benefits from changes in reported earnings. They are not independent measurements of physical GPU lifetimes.

## Facts

- Effective January 1, 2023, CoreWeave changed "computing equipment utilized in data centers from five to six years" (Note 1, Property and Equipment, Net, p. 94). Original retrospective disclosure of the accounting estimate, not observed six-year GPU survival. ^f1
- The 2023 accounting effect was "a reduction in total expenses of $ 20 million" (same section). For 2023; original financial impact, based on covered computing equipment. ^f2
- The filing states "Depreciation and amortization are calculated on a straight-line basis" (same section). At December 31, 2025; original accounting method. The technology-equipment category uses six years. ^f3

## Views

- CoreWeave attributes its revised estimate to advances in hardware performance, software optimization and data-center design. The cloud vendor has a commercial incentive to defend the economic durability of its installed fleet; accounting assertions do not supply a survival distribution. ^v1

## Summary

CoreWeave’s 2025 annual filing repeats a January 2023 change in estimated useful life for computing equipment used in data centers, from five to six years. The stated reasons are improvements in hardware performance, software optimization and data-center design. The company reports that this reduced 2023 total expenses by $20 million, while the current technology-equipment category uses six-year straight-line depreciation.

The estimate is broader than a chip-generation-specific service life. It does not report how many original A100, H100 or later GPUs survived to a given age, what fraction of replacements were failures, or how much equipment was resold. It also does not guarantee a particular accelerator’s continued commercial attractiveness for the whole accounting period. Maintenance and repairs that do not extend asset lives are expensed, rather than being independent evidence about fleet longevity.

The filing’s service-contract structure matters for interpreting renewal evidence: CoreWeave generally retains discretion over server selection and deployment. A customer committing to cloud capacity is not necessarily leasing an identified, immutable physical GPU cohort. [[CoreWeave Q2 2026 earnings call - A100 capacity contracted into 2029]] supplies a separate original management statement about older-generation service demand. The Q2 2026 interim filing was checked for a material policy/estimate change; none was identified in its statements addressing that issue, as logged.

## Key numbers

- The accounting years, dates and reporting impacts are in Facts above; each is tied to its category and reporting period. None is a measured chip survival rate.

## Methods and limits

Prospective accounting estimates and reported financial impacts. The quotations are from prose; no flattened balance-sheet column is used to infer accelerator counts. The reviewed passages contain no GPU-generational installed-stock census or observed distribution of permanent retirement ages.
