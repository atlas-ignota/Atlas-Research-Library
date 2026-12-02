---
type: "source"
kind: "post"
title: "Global AI computing capacity is doubling every 7 months"
author: ["You, Josh", "Somala, Venkat", "Edelman, Yafah", "Emberson, Luke"]
issued: "2026-01-09"
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/ai-chip-production"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI investment, financing and supply chain"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
license: "Creative Commons Attribution"
status: "unreviewed"
standing: "noncanonical"
---

# Global AI computing capacity is doubling every 7 months

**Provenance.** Primary January 9, 2026 Epoch analysis; read the page’s complete explanation, limitations and generation-labelled quarterly data. The downloaded table is marked updated February 16, 2026 and includes incomplete 2025Q4 rows. Followed its separate sales-methodology page. Global AI computing capacity is doubling every 7 months - Full text.

**Who is behind it.** Epoch researchers reconstruct chip volumes from revenue, company disclosures and industry analysis. Public replication materials are linked. This is modeled global supply, with prices and product splits uncertain, rather than a direct operational fleet census. The article does not identify funding for this particular study.

## Facts

- The actual estimated trend is in "the number of H100 equivalents sold quarterly" (Analysis), yielding "3.3x per year since 2022 (90% CI: 2.7x to 4.1x)" (same section). As of January 2026 analysis; original log-linear regression on quarterly **sales flow**, despite the capacity-stock wording of the title. ^f1
- The authors explicitly say "Our data tracks chip sales, not deployments" and "We do not account for depreciation" (Limitations). As of January 2026; original scope and modeling decisions. This does not identify chips installed, powered, occupied or retired. ^f2
- Coverage starts at "2022Q1" for NVIDIA and "2022Q4" for Google, but "2024Q1" for the other designers (Limitations). As of January 2026; original dataset boundary. Missing earlier data are not added back. ^f3
- The page reports "NVIDIA AI chips currently account for over 60% of total compute" (opening). As of January 2026 analysis; original supply-based estimate across major designers, not NVIDIA’s share of live task throughput. ^f4

## Views

- You and colleagues judge omitted earlier non-NVIDIA/non-Google supply and ignored depreciation small relative to rapid supply growth (Limitations). This is their robustness assessment; no direct permanent-retirement series validates it. ^v1

## Summary

This study extends earlier NVIDIA-only accounting to other major chip designers. Its table provides quarterly units and H100-equivalent capacity for A100/A800, Hopper variants, Blackwell variants, Google TPU generations, AMD accelerators, Huawei Ascend and Trainium. The accompanying sales-methodology page explains revenue-to-product allocations, average selling prices, and company disclosures used to infer quantities. Some families are combined because companies do not break them out, notably H100 with H200 and B100 with B200.

The headline growth estimate is 3.3 times per year, or a seven-month doubling time, with a 90% doubling interval of six to eight months. The regression described in the methods is on quarterly H100-equivalents sold. It should not be presented as a direct measurement of the operational stock’s age distribution. Similarly, the cumulative supply chart ignores retirement/depreciation and does not adjust for all installation delays.

The source supports generation-resolved supply estimates with uncertainty intervals. Its incomplete calendar-quarter flags matter: vendor fiscal quarters end on different dates, and the final quarter in this edition does not have full coverage. The historical start also varies by designer. A future analyst can use this supply series as one input to stock modeling, but would need distinct assumptions for installation lags, continued operation, physical retirement and actual workload performance. The older NVIDIA stock analysis makes different choices on those points and uses a different precision basis.

## Key numbers

- Quarterly compute-sales growth: 3.3×/year, 90% interval 2.7–4.1 (Analysis; f1).
- Doubling time: seven months, 90% interval six to eight months (Analysis).
- NVIDIA reported supply-based share: over 60% (opening; f4).

## Methods and limits

Log-linear regression and analytic slope confidence intervals. Sales uncertainty, prices, generation bucketing and fiscal/calendar interpolation remain distinct from the fitted trend’s statistical confidence interval. No table chip count is quoted here without additional structured row/column verification; full accessible data are retained in the full text.
