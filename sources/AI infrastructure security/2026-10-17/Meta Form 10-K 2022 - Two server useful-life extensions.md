---
type: "source"
kind: "report"
title: "Meta Platforms, Inc. — Form 10-K for fiscal 2022"
author: ["Meta Platforms, Inc."]
issued: "2023-02-02"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/Archives/edgar/data/1326801/000132680123000013/meta-20221231.htm"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security", "Epistemics and persuasion"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Meta Platforms, Inc. — Form 10-K for fiscal 2022

**Provenance.** Primary Meta Platforms, Inc. annual report for fiscal 2022, found through targeted searches and read from the original SEC filing’s helper text. Read the named accounting-policy and estimate passages; the unrelated financial/business sections were not substantively reviewed. Filing date is used as issued; fiscal year is in the title.

**Who is behind it.** Meta Platforms, Inc. reports its own financial estimates in a public SEC filing. These are accountable corporate disclosures, but management chooses useful-life assumptions and benefits from changes in reported earnings. They are not independent measurements of physical GPU lifetimes.

## Facts

- Meta extended the majority of server/network assets "from four years to 4.5 years, effective the second quarter of 2022" (Note 1, Use of Estimates, p. 91). As disclosed February 2, 2023; original first 2022 accounting change. ^f1
- Meta then "further extended the useful lives to five years effective the fourth quarter of 2022" (same section). Original second 2022 change; it has a different effective quarter from the first. ^f2
- The revisions produced "a reduction in depreciation expense of $ 860 million and an increase in net income of $ 693 million" (same section). For 2022; original combined accounting impact, not a fleet-retirement count. ^f3

## Views

- Meta attributes both revisions to expected longer refresh cycles in its data centers (Note 1). This is an operator forecast embedded in accounting, without a published distribution of actual refresh ages. ^v1

## Summary

Meta made two accounting changes in 2022, not one: a majority of servers and network assets moved from four to four-and-a-half years in the second quarter, then to five years in the fourth quarter. The filing attributes both revisions to expected longer data-center refresh cycles and says the new estimates were applied prospectively to assets existing at each change date. Their combined reported effect in 2022 was $860 million lower depreciation and $693 million higher net income.

This is useful primary evidence that a major operator expected to retain infrastructure longer. It remains an estimate with a broad asset scope. Neither the stated refresh rationale nor the accounting impact gives actual physical retirement dates, the share subsequently sold, or the distribution by GPU generation. The phrase majority of assets is itself narrower than all servers or all compute capacity.

For a later change in the same series, [[Meta Form 10-K 2025 - Five-to-five-and-a-half-year server lives]] records the January 2025 extension for most assets to five-and-a-half years and the current disclosed category range. Each fiscal report is a distinct work; linking them preserves the history while keeping the two 2022 effective quarters separate.

## Key numbers

- The accounting years, dates and reporting impacts are in Facts above; each is tied to its category and reporting period. None is a measured chip survival rate.

## Methods and limits

Prospective accounting estimates and reported financial impacts. The quotations are from prose; no flattened balance-sheet column is used to infer accelerator counts. The reviewed passages contain no GPU-generational installed-stock census or observed distribution of permanent retirement ages.

## 2026-10-19 — codex-2 — gpt-6 (Codex; serving variant not exposed)

**Provenance.** Reopened the original SEC filing with fetch-source and read Limitations of Key Metrics and Other Data, pp. 4–6, for a separate account-denominator question. New area: Epistemics and persuasion. Existing server-lifetime claims were not rereviewed.

**Who is behind it.** Meta management's own securities disclosure; internal activity/account-linkage signals, limited manual samples and judgment. Audience incentives and disclosure obligations both matter; no outside classification sample is supplied.

### Facts

- Q4 2022: duplicate accounts "approximately 11% of our worldwide MAUs" and false accounts "approximately 4-5% of our worldwide MAUs" (p. 5, Facebook Metrics). Original annual Facebook account estimates. The duplicate and false categories are separate; neither means all automated traffic. ^f20261019c2-1
- Q4 2022 family estimate: "approximately 3% of our worldwide MAP consisted solely of violating accounts" (p. 5, Family Metrics). Original denominator is estimated unique monthly people across Facebook, Instagram, Messenger and WhatsApp; a person with one nonviolating account is excluded. Not the same population or numerator as Facebook false accounts. ^f20261019c2-2
- False accounts comprise "user-misclassified accounts" and "violating accounts"; duplicate is an account additional to the principal account (p. 5). Original category definitions. ^f20261019c2-3

### Views

- Meta warns of significant measurement difficulty and potential difference from actual counts (pp. 4–5). General family-metric model error should not be used as a fake-account confidence interval. ^v20261019c2-1

### Summary and limits

The filing simultaneously reports 11% duplicate and 4–5% false Facebook-MAU accounts, and about 3% family-MAP violating-only people. They cannot be plotted as three estimates of one fake/bot population. See [[Meta Form 10-K 2023 - Last Facebook MAU and family MAP account estimates]] and [[Meta Form 10-K 2024 - Violating-only daily active people]] for the subsequent reporting transition. No overlap table or independent global fake-account sample was found in the reviewed passages.
