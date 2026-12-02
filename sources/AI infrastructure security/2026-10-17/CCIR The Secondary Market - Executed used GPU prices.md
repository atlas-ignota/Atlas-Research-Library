---
type: "source"
kind: "webpage"
title: "The Secondary Market"
author: ["Compute Credit Index Research LLC"]
publisher: "Compute Credit Index Research LLC"
link: "https://ccir.io/hardware"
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

# The Secondary Market

**Provenance.** Primary CCIR hardware webpage, captured October 17, 2026; page as-of October 16, with the executed-price record through October 12. Read the table, accessible chart labels, methodology and [data terms](https://ccir.io/documents/data-terms). No full text/dataset is republished: terms §03 require permission for "redistribution of series or series history"; §02 permits attributed quotation of published values.

**Who is behind it.** Compute Credit Index Research LLC describes itself as an independent compute-price and credit-data publisher, formed March 11, 2026. It says it holds no positions and clears no trades. This is a recently formed commercial data source, not an exchange or independently audited transaction tape. Underlying eBay captures are reportedly archived but individual listings are not published for inspection.

## Facts

- The executed record uses "Sold prices of used GPUs, recorded by hand from eBay sold-listing observations" (Method, Executed record). As captured October 17, 2026; original collector’s method, not verified end-user deployment. It distinguishes sold listings from dealer asks and from income-model valuations. ^f1
- The table’s trailing-90-day **executed median / sold-listing n** is V100 16GB **$224 / 101**; V100 32GB **$649 / 132**; A100 40GB **$3,611 / 34**; A100 80GB SXM4 **$5,200 / 8**; H100 80GB SXM5 **$11,700 / 7** (The record, Model table; accessible chart labels repeat each pairing). As of the October 12, 2026 sales cutoff; original CCIR collected values. Header "Executed median (90d)" and each model’s following n were checked against both table and accessible labels; n is sold listings, not physical units. ^f2
- The table explains "Intro = general availability; age as of 2026-10-12" (Table notes). Original definition: age is time since the **model’s** release, not observed service age of each sold card. ^f3
- The source is internally inconsistent about lot handling: its table says three-year volume includes "cards, lots, servers", whereas Method says "Lots, servers, converted cards and mislabeled parts are left out" (Table notes; Method). As read October 17, 2026; unresolved source-level scope conflict, especially for unit-volume interpretation. ^f4

## Views

- CCIR presents completed-sale observations and posted dealer asks as checks on a separate income-based valuation model (Market value; Method). Modeled earning lives and residual values are assumptions and outputs, not observed physical service or executed resale prices. ^v1

## Summary

CCIR provides a rare publicly accessible secondary-market record that attempts to separate three different prices: completed retail sales, current asking prices, and modeled value of an earning installed unit including server/network costs. This separation matters because dealer asks substantially exceed observed executed prices for some models, and model valuations depend on assumed future rental revenue, costs and discount rates.

The selected quoted rows show continued transactions in V100s, A100s and H100s. Samples are thin for the high-end accelerator variants: only eight A100 80GB SXM4 and seven H100 80GB SXM5 sold listings enter their respective ninety-day medians. These figures support an observed retail transaction record for those model descriptions, not a precise estimate of the much larger institutional resale market. Physical unit volume differs from listing count, and device condition, bundled components and form factor also matter.

The page’s age axis is generation age since general availability. It cannot establish how many years each transacted device had actually run. Its handling of lots and complete servers is also described inconsistently between table notes and methodology. Individual captures are not public, preventing independent reconciliation in this session.

The record is useful evidence that older designs can retain buyers, with strong restrictions on extrapolation. It does not measure time to first resale, remaining operating life after sale, utilization or the fraction of global computing power available outside a new-chip safeguard. The source’s series-redistribution restriction is honored by quoting only selected attributed values rather than making a full-text or dataset copy in the published library.

## Key numbers

- Selected ninety-day executed medians and listing counts appear in f2; all are per quoted model, not universal generation prices.
- Sales cutoff October 12; page update October 16; accessed October 17, 2026. These are distinct dates, not an issued date for an undated evolving work.

## Methods and limits

Hand-collected sold-listing observations with unpublished raw captures, small higher-end samples and an unresolved lot/server scope inconsistency. Current asks and income-model outputs are deliberately excluded from the quoted executed values. No inference about physical lifetime is made from generation age.
