---
type: "source"
kind: "post"
title: "The stock of computing power from NVIDIA chips is doubling every 10 months"
author: ["Emberson, Luke", "Owen, David"]
issued: "2025-02-13"
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/nvidia-chip-production"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
license: "Creative Commons Attribution"
status: "unreviewed"
standing: "noncanonical"
---

# The stock of computing power from NVIDIA chips is doubling every 10 months

**Provenance.** Primary Epoch analysis dated February 13, 2025; read the article, accessible generation table and complete methods/assumptions from the fetched primary page. Data download is marked updated November 21, 2025, while the displayed series ends 2024Q4. This edition must not be treated as an October 2026 stock census. The stock of computing power from NVIDIA chips is doubling every 10 months - Full text.

**Who is behind it.** Epoch researchers use their hardware/cluster datasets and NVIDIA filings to estimate unobserved holdings. Replication code is linked. The strong extrapolation from visible large clusters and assumed failure lifetimes are analytical choices, not operator-reported counts. Funding for this individual analysis is not stated.

## Facts

- The modeled NVIDIA stock is "3.9e21 FLOP/s, with a 90% confidence interval of 3.6e21 - 4.7e21 FLOP/s" (Analysis, Estimate Trend in Aggregate FLOP/s). As of the displayed end-2024 series; original estimate of installed capacity, normalized using dense FP16 tensor throughput, about four million H100-equivalents. It excludes gaming and non-NVIDIA accelerators. ^f1
- The headline historical trend is "2.3x per year, with a 90% confidence interval of 2.2 - 2.5x" (same section). As of February 2025 analysis, fitted since 2019; original estimate of modeled **stock**, unlike the later quarterly-sales trend. ^f2
- The service-life assumption is "a normally distributed lifespan with a mean of 5 years and a standard deviation of 1.5 years" (Assumptions). As of February 2025; original model assumption based on other studies, **not a measured fleet-retirement distribution**. The authors acknowledge the motivating failures "are not necessarily catastrophic" (same section). ^f3
- The method shifts revenue to operation using a "constant 3 month delay" (Assumptions). As of February 2025; original assumption, tested against one- and six-month alternatives. This is shipment-to-installation timing, distinct from service life and resale timing. ^f4
- For secondary-market double counting the authors assume, conditionally, "the average GPU remains in a data center for 3 years before being sold" (Assumptions). As of February 2025; illustrative scenario, **not observed resale age**. At 2.3× annual growth they bound its aggregate contribution by roughly 1/12; it can nevertheless extend older generations’ tails. ^f5

## Views

- Emberson and Owen judge the aggregate growth result insensitive to alternative lifetime means of three and nine years, because recent purchases dominate a rapidly growing stock. They do not demonstrate that old chips become unusable after three years (Assumptions). ^v1

## Summary

Epoch reconstructs installed NVIDIA data-center capacity by estimating monthly GPU additions in known clusters and scaling spending to NVIDIA revenue. The visible sample accounts for about one-fifth of total spend; the model assumes unseen purchases have the same generation mix as observed clusters. Prices are estimated from the hardware dataset and reduced over time; installation is lagged behind revenue, superseded clusters are removed, and assumed hardware-failure lifetimes reduce older capacity.

The displayed generation series ends in 2024Q4. Its accessible table attributes roughly 77% of dense-FP16 capacity to Hopper, 21% to Ampere and 2% to Volta. These are modeled performance shares, not shares of physical chip counts or utilization. The prose reports approximately 3.9×10²¹ FLOP/s overall, with a 90% interval of 3.6–4.7×10²¹, and approximately four million H100-equivalents. This H100 conversion uses FP16; later Epoch sales/ownership work uses peak dense eight-bit performance and should not be silently joined to it.

The article is valuable because it exposes the assumptions behind generation turnover. Five-year mean physical lifetime and three-year resale timing are assumptions, with the latter only an illustrative double-counting calculation. Failure incidents do not necessarily require chip disposal. The aggregate estimate is relatively stable under alternate service-life assumptions while the residual amount of older uncontrolled hardware can remain strategically important. An installed stock’s declining percentage can reflect new purchases rather than physical removal of old units.

## Key numbers

- Modeled stock: 3.9×10²¹ dense-FP16 FLOP/s, 90% interval 3.6–4.7×10²¹ (Analysis; f1).
- Growth: 2.3×/year, 90% interval 2.2–2.5 (f2).
- 2024Q4 accessible rows: Hopper 3.0e21 / 0.77; Ampere 8.2e20 / 0.21; Volta 8.1e19 / 0.02 (Cumulative computing power from NVIDIA chips, columns Cumulative FLOP/s and Relative FLOP/s; rounded). Row identities and both named columns were checked in the primary page’s accessible table; values are model outputs, not a hardware census.

## Methods and limits

Revenue extrapolation, public-cluster selection and uncertain prices drive totals; hardware replacement, permanent failures and resale are incompletely observed. Published primary studies should take precedence over the article’s shorthand descriptions of their fleets. The superseding 2026 all-designer sales analysis changes coverage, normalization and depreciation treatment.

## 2026-10-17 — codex-1 — gpt-6 (Codex): half-share statement behind the FlexHEG citation

**Provenance of addition.** Read the primary February 2025 article's opening, methods and assumptions from a fresh helper fetch. Existing topics and full text are preserved.

### Facts

- The opening says "older generations tend to contribute less than half of cumulative compute around 4 years after their introduction." As of February 13, 2025 analysis; original historical-model generalization. Its denominator is installed NVIDIA data-center capacity in dense FP16 FLOP/s (methods), including neither gaming nor other vendors. It is a generation-share statement, not a 50% safeguard-coverage forecast for all unmodified generations combined. ^c1-20261017-coverage-f1

**Citation boundary.** FlexHEG Part II pp.8–9 cites this work for its own 2.7–3.9-year inference about old hardware leaving frontier development. That exact range and frontier-use endpoint were not found in the Epoch prose read here. The source's explicit half-share statement must not silently become a physical-retirement or all-world-compute claim. Five-year mean failure life and illustrative three-year resale timing are already recorded in f3 and f5; neither is an observed universal retirement age.
