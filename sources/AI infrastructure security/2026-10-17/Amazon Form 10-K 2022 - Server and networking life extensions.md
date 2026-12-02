---
type: "source"
kind: "report"
title: "Amazon.com, Inc. — Form 10-K for fiscal 2022"
author: ["Amazon.com, Inc."]
issued: "2023-02-03"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/1018724/000101872423000004/amzn-20221231.htm"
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

# Amazon.com, Inc. — Form 10-K for fiscal 2022

**Provenance.** Primary Amazon.com, Inc. annual report for fiscal 2022, found through targeted searches and read from the original SEC filing’s helper text. Read the named accounting-policy and estimate passages; the unrelated financial/business sections were not substantively reviewed. Filing date is used as issued; fiscal year is in the title.

**Who is behind it.** Amazon.com, Inc. reports its own financial estimates in a public SEC filing. These are accountable corporate disclosures, but management chooses useful-life assumptions and benefits from changes in reported earnings. They are not independent measurements of physical GPU lifetimes.

## Facts

- Effective January 1, 2022, Amazon changed "servers from four years to five years" (Note 1, Use of Estimates, p. 41). Original server accounting-life change. ^f1
- Effective the same date, Amazon changed "networking equipment from five years to six years" (same section). Original networking accounting-life change; different starting and ending life from servers. ^f2
- Amazon reports "a reduction in depreciation and amortization expense of $ 3.6 billion and a benefit to net loss of $ 2.8 billion" (same section). For 2022; original reported accounting effect, rather than cash or realized hardware longevity. ^f3

## Views

- Amazon attributes longer useful lives to continuing improvements in hardware, software and data-center designs (Note 1). It does not quantify physical-fleet survival or distinguish GPU models. ^v1

## Summary

Amazon’s 2022 annual filing documents separate prospective revisions to servers and networking equipment effective January 1, 2022. Servers moved from four to five years, while networking equipment moved from five to six. The company attributes the revisions to continuing improvements in hardware, software and data-center design. For covered preexisting and newly acquired assets, the reporting effect was $3.6 billion lower depreciation and amortization expense and a $2.8 billion benefit to net loss.

The disclosure is a primary source for the accounting chronology. Its broad equipment categories do not establish actual retention ages for AI accelerators. In particular, the six-year number in this filing concerns networking, not the contemporaneous server estimate. There are no disclosed GPU-generation counts, physical failure rates, resale ages, or permanent-retirement shares in the quoted passage.

Amazon later increased server lives from five to six years in January 2024, then shortened a subset of servers and networking equipment to five years in January 2025. [[Amazon Form 10-K 2024 - Life extension reversal and early retirements]] preserves the transition and a separate early-retirement decision; [[Amazon Form 10-K 2025 - Shorter lives for a subset of equipment]] records implementation. Those later changes should not be backdated to the 2022 policy.

## Key numbers

- The accounting years, dates and reporting impacts are in Facts above; each is tied to its category and reporting period. None is a measured chip survival rate.

## Methods and limits

Prospective accounting estimates and reported financial impacts. The quotations are from prose; no flattened balance-sheet column is used to infer accelerator counts. The reviewed passages contain no GPU-generational installed-stock census or observed distribution of permanent retirement ages.
