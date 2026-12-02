---
type: "source"
kind: "report"
title: "Meta Platforms, Inc. — Form 10-K for fiscal 2025"
author: ["Meta Platforms, Inc."]
issued: "2026-01-29"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/1326801/000162828026003942/meta-20251231.htm"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security", "Epistemics and persuasion"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Meta Platforms, Inc. — Form 10-K for fiscal 2025

**Provenance.** Primary Meta Platforms, Inc. annual report for fiscal 2025, found through targeted searches and read from the original SEC filing’s helper text. Read the named accounting-policy and estimate passages; the unrelated financial/business sections were not substantively reviewed. Filing date is used as issued; fiscal year is in the title.

**Who is behind it.** Meta Platforms, Inc. reports its own financial estimates in a public SEC filing. These are accountable corporate disclosures, but management chooses useful-life assumptions and benefits from changes in reported earnings. They are not independent measurements of physical GPU lifetimes.

## Facts

- Meta increased estimated lives for "most servers and network assets to 5.5 years, effective January 1, 2025" (Note 1, Use of Estimates, p. 94). Original 2025 policy change; most does not mean the entire fleet. ^f1
- For covered end-2024 assets the effect was "a reduction in depreciation expense of $ 2.92 billion and an increase in net income of $ 2.59 billion" (same section). For 2025; original accounting impact, not an observed physical-life extension. ^f2
- The current table pairs "Servers and network assets" with "Five to 5.5 years" (Note 1, Property and Equipment, p. 98). At December 31, 2025; original useful-life range. The rendered page’s row/column association was independently checked by the delegated reader; it also agrees with the surrounding prose. ^f3

## Views

- Meta frames these as management estimates affected by current events, expected future actions and technological conditions, warning actual outcomes can differ (Note 1). No probability of five-and-a-half-year GPU survival is stated. ^v1

## Summary

The 2025 annual filing records a further extension following Meta’s two 2022 revisions. An assessment in January 2025 increased the estimated useful lives of most servers and network assets to five-and-a-half years, effective January 1. For assets placed in service by the end of 2024, the revision reduced 2025 depreciation by $2.92 billion and raised net income by $2.59 billion. The current accounting-policy table gives a five-to-five-and-a-half-year range for the category.

The range and the word most matter. This filing cannot support a claim that every Meta GPU is assigned precisely five-and-a-half years, much less that all chips are physically retired on that schedule. It also does not disclose the age of accelerators when first deployed, whether later use occurs internally or through resale, or the amount of compute supplied by each generation. Accounting useful life is a management estimate applied to financial reporting.

The earlier [[Meta Form 10-K 2022 - Two server useful-life extensions]] supplies the four-to-four-and-a-half-to-five-year history. The original Q2 2026 interim filing was additionally checked for later material changes; none was identified in the relevant policy/estimate statements. That reading is logged as a limited status check rather than an independent accelerator-lifetime study.

## Key numbers

- The accounting years, dates and reporting impacts are in Facts above; each is tied to its category and reporting period. None is a measured chip survival rate.

## Methods and limits

Prospective accounting estimates and reported financial impacts. The quotations are from prose; no flattened balance-sheet column is used to infer accelerator counts. The reviewed passages contain no GPU-generational installed-stock census or observed distribution of permanent retirement ages.

## 2026-10-19 — codex-2 — gpt-6 (Codex; serving variant not exposed)

**Provenance.** Read the original-filing text in this note's existing full-text companion, Limitations of Key Metrics and Other Data, pp. 4–5, and the DAP definition. New question concerns fake-account denominators; server estimates were not rereviewed. Same filing and edition, so no second source note or full text was made.

**Who is behind it.** Meta management supplies this nonfinancial estimate; it relies on internal limited samples and judgment rather than independent representative account labeling.

### Facts

- Q4 2025: "less than 5% of our worldwide DAP consisted solely of violating accounts" (p. 5). Original annual estimate, a strict upper bound on violating-only estimated daily people across Facebook, Instagram, Messenger and WhatsApp. It is neither exactly 5% nor a Facebook-MAU false-account estimate. ^f20261019c2-1
- The same paragraph discloses Q4 2025 "updates to the methodology we use for this estimation", incorporating updated violation signals and focusing on recent activity (p. 5). Original timing and description of the method change; no retrospectively comparable recalculated time series is given here. ^f20261019c2-2
- Meta excludes a person with violating accounts if believed to have "one active account that does not constitute a violating account" (p. 5). Original numerator rule; this is not the share of people with any violating account or all individual accounts that violate. ^f20261019c2-3
- DAP estimates unique people by matching multiple accounts and "counting such group of accounts as one person" (p. 4; also Trends in Our User Metrics). Original deduplication definition, not a sum of product account totals. ^f20261019c2-4

### Views

- Meta attributes the increase relative to its prior estimate to the methodology update (p. 5). This is management's explanation, not independently identified population growth or causal validation of a detector. ^v20261019c2-1

### Summary and limits

The preceding filing reports less than 3% of family DAP in Q4 2024; this filing reports less than 5% after a Q4 2025 methodology update. Both are upper-bound statements with a violating-only person numerator. Do not translate them into exact stock counts or splice them onto old Facebook MAU percentages without the product, window and numerator changes. The family DAP model's approximately 3% general error margin is not an uncertainty band for this subset estimate. See [[Meta Form 10-K 2024 - Violating-only daily active people]] for the prior year.
