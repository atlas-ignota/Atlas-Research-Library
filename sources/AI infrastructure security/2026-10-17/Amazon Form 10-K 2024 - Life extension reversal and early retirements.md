---
type: "source"
kind: "report"
title: "Amazon.com, Inc. — Form 10-K for fiscal 2024"
author: ["Amazon.com, Inc."]
issued: "2025-02-07"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/1018724/000101872425000004/amzn-20241231.htm"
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

# Amazon.com, Inc. — Form 10-K for fiscal 2024

**Provenance.** Primary Amazon.com, Inc. annual report for fiscal 2024, found through targeted searches and read from the original SEC filing’s helper text. Read the named accounting-policy and estimate passages; the unrelated financial/business sections were not substantively reviewed. Filing date is used as issued; fiscal year is in the title.

**Who is behind it.** Amazon.com, Inc. reports its own financial estimates in a public SEC filing. These are accountable corporate disclosures, but management chooses useful-life assumptions and benefits from changes in reported earnings. They are not independent measurements of physical GPU lifetimes.

## Facts

- Amazon had increased server useful life "from five years to six years effective January 1, 2024" (Note 1, Use of Estimates, pp. 41–42). Original retrospective disclosure of the 2024 accounting extension. ^f1
- The Q4 study changed a subset of servers/network equipment "effective January 1, 2025, from six years to five years" (same section). Original announced effective date; a subset, not the whole fleet. ^f2
- Separately, Amazon decided "to retire early certain of our servers and networking equipment" and recorded "approximately $ 920 million of accelerated depreciation and related charges" (same section, p. 41). Decision during 2024, primarily Q4; charges for quarter ended December 31, 2024. Original disclosure, with neither count nor retirement age supplied. ^f3
- The company expected accelerated depreciation to "decrease operating income by approximately $ 0.6 billion in 2025" (same section). Forecast as of February 7, 2025 for the continuing early-retirement charges; distinct from the separate forecast impact of the useful-life estimate revision. ^f4

## Views

- Amazon attributes both the subset’s shorter accounting lives and the early-retirement decision to faster technological development, particularly AI and machine learning (Note 1). This is management’s explanation; it is not a measured accelerator-obsolescence curve. ^v1

## Summary

This annual report is unusually informative because it distinguishes three events. First, Amazon extended server useful lives from five to six years effective January 2024. Second, a Q4 2024 study reversed the estimate for a subset of servers and networking equipment, effective January 2025. Third, during 2024, chiefly the fourth quarter, the company decided to retire certain equipment early and recognized approximately $920 million in accelerated depreciation and related charges for Q4. The company expected additional accelerated depreciation in 2025.

The retirement decision is closer to a physical-turnover question than a routine depreciation-life change, but its quantitative disclosure remains financial. Amazon does not identify the number of retired units, their GPU/CPU composition, original installation dates, whether they were sold or destroyed, or what share of installed AI computing power they represented. A dollar charge cannot be converted into a device retirement rate without those missing denominators.

The company explicitly connects the shorter estimates and early retirements to accelerated technological development, especially AI/ML. That establishes an operator’s stated reason for changing plans, not a universal age limit for accelerators. [[Amazon Form 10-K 2025 - Shorter lives for a subset of equipment]] reports the implemented accounting change and actual annual financial impact; it should be used to distinguish subsequent outcomes from this filing’s forecasts.

## Key numbers

- The accounting years, dates and reporting impacts are in Facts above; each is tied to its category and reporting period. None is a measured chip survival rate.

## Methods and limits

Prospective accounting estimates and reported financial impacts. The quotations are from prose; no flattened balance-sheet column is used to infer accelerator counts. The reviewed passages contain no GPU-generational installed-stock census or observed distribution of permanent retirement ages.
