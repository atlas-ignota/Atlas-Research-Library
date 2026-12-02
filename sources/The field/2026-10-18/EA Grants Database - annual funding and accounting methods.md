---
type: "source"
kind: "dataset"
title: "EA Grants Database"
author: ["Foerster, Brian"]
publisher: "EA Grants Database"
link: "https://www.eagrantsdatabase.org/"
tier: 2
accessed: "2026-10-18"
areas: ["The field"]
topics: ["AI safety funding series and accounting"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EA Grants Database

**Provenance.** Found while tracing current grant databases; read the complete [About/methods page](https://www.eagrantsdatabase.org/about) via fetch-source on 2026-10-18. The public source-code documentation was identified, but the scraping pipeline was not executed. No AI-only total was inferred from the headline EA total.

**Who is behind it.** A public compilation maintained by Brian Foerster, combining funder disclosures and public filings. This is a secondary accounting model with transparent decisions, not audited funder cash accounts. It includes causes and organizations useful to the EA community without judging whether each is actually EA.

## Facts

- About describes "over 7,600 grants totaling approximately $7.6 billion, spanning 2012 to 2026" (What this is). These are broad EA-related grants, not AI safety alone; the live homepage count may change separately. Source-reported compilation size as of retrieval. ^f1
- Categories include "Long-Term & Existential Risk" (Processing, Categories); all SFF grants are placed there, rather than individually screened for AI work. Founders Pledge totals cannot be split by cause. The category is therefore not an AI-safety denominator. Original compiler method. ^f2
- Regrantor BlueDot and Manifund grants are "counted net of the tracked grants that funded it"; their full contribution changes if upstream funders are removed (Data sources). The compiler also removes duplicated Coefficient/GiveWell flows and fuzzy-matches same-recipient, same-year amounts within 10% (Deduplication). These are attribution rules, not original donor statements. ^f3
- A residual fills coverage gaps when they exceed "both $100,000 and 5%" of a published annual total (Residual grants). These synthetic records supply dollars without itemized grants. Founders Pledge residuals are grants paid from IRS filings, unlike some award-date inputs. ^f4
- The inflation option uses "constant 2025 US dollars" and CPI-U; current and prior-year public records can be incomplete (Inflation adjustment; Limitations). FTX Future Fund is excluded because fulfilled, unfulfilled and clawed-back grants cannot be reliably separated. Original methods, retrieved 2026-10-18. ^f5
- The companion financials model carries multi-year grant amounts forward into later revenue years and warns that recipients' fiscal years may differ from calendar grant dates (Grant timing and carry-forward; Limitations). Those adjusted revenue bars are another measure, not grant-year totals. ^f6

## Views

- The compiler calls disclosed-data totals a lower bound and recommends older, substantially complete years for trend analysis (Limitations). This is a coverage judgment; estimates and residuals still prevent interpreting the displayed total as a simple audited sum. ^v1

## Summary

The database is a useful contemporary source of funder/year charts, with richer accounting documentation than most informal funding estimates. It combines official archives, public APIs, recommendation ledgers, annual filings and Trace-sourced records. It explicitly models regranting, duplicates, residual annual amounts, inflation and fiscal-year mismatches.

Those choices answer different questions. Attribution to the proximate grantmaker makes Coefficient smaller than its own total money moved, while preventing repeated GiveWell flows. Netting tracked upstream support against BlueDot and Manifund changes the displayed contribution when filters change. Missing itemized amounts can be replaced with synthetic residuals, so a grant count and a dollar total have different evidential bases. Funders reporting payments are mixed with award databases and recommendation ledgers.

For AI safety, the chief limitation is category breadth. Long-Term & Existential Risk includes non-AI work and all SFF recommendations; some funds lack per-grant classifications. The project cannot establish an exact AI-only technical/governance split without further review. Publication lag is material for 2025 and 2026. The companion organization finances can help identify realized spending, but its carry-forward allocations are modelled associations, not evidence of specific cash transfers.

## Key numbers

Source headline approximately $7.6bn across 2012–2026 (^f1); fuzzy duplicate tolerance 10% (^f3); residual thresholds $100k and 5% (^f4). None is a field-wide AI-safety total.

## Methods and limits

Secondary compilation; changing coverage; broad taxonomy; synthetic residuals; selective deduplication; incomplete current years; some funders missing. About was fully read, underlying grants not independently audited.
