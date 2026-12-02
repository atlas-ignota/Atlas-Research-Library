---
type: source
kind: dataset
title: "U.S. merchandise imports of grain-oriented electrical steel, transformer laminations and cores: Census statistics through USITC DataWeb, 2024-2026 snapshot"
author: ["U.S. Census Bureau","U.S. International Trade Commission"]
publisher: "U.S. International Trade Commission"
link: "https://dataweb.usitc.gov/"
accessed: 2026-10-18
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Transformer materials, production expansions and trade policy"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# U.S. merchandise imports of grain-oriented electrical steel, transformer laminations and cores: Census statistics through USITC DataWeb, 2024-2026 snapshot

**Provenance.** Official Census merchandise-trade statistics retrieved through USITC DataWeb's anonymous public website service on 2026-10-18; seven HTS-10 codes, all origin countries, all districts/programs/rate provisions, actual units and customs dollars. Both general imports and imports for consumption were read. Direct Census API returned a Missing Key page; no direct Census API figures are claimed. The specified fetch-source helper returned only the DataWeb application title, so the actual query responses, rather than that empty extraction, supply the retained tables. Full snapshot: US GOES and transformer-core imports by origin - Census-USITC 2024-2026 - Full text.

**Who is behind it.** Census compiles the official customs statistics; USITC distributes them. These are the same underlying federal series, not independent estimates. Importer classification/reporting errors and later revisions remain possible. No privately supplied credentials or accounts were used.

## Facts

- The service reports current year "2026" and current month "08" (getGlobalVars). The monthly query actually returns January through August, with no later month. As of 2026-10-18; original official service metadata and monthly data. 2026 is January-August YTD, not a full year. ^f1
- Across the four raw-GOES codes, calculated general-import totals are 36,065.483 tonnes in 2024, 19,932.883 in 2025, and 18,391.122 in January-August 2026. Original returned quantity label: "kilograms" (general first-quantity tables). As of 2026-10-18; tonnes here are exact kg/1,000, and world-query totals and country sums agree for each code. ^f2
- The three processed-component codes have calculated general-import mass totals of 133,309.072 tonnes in 2025 and 72,529.322 in January-August 2026. Their mass label is "General Second Unit of Quantity"; their first unit is "number". As of 2026-10-18; original official data, summed across three distinct codes. No core mass is reported for 2024: [[Transformer-part kilogram reporting begins in 2025 - USITC 484f changes]] documents the January 2025 addition. ^f3
- For example, the laminations/Canada second-quantity row reports "11,076,942" kg in 2025; the wound-cores/Canada row reports "57,982,297" kg (HTS 8504909634 and 8504909642, respectively). As of 2026-10-18; original country/year/measure cells, equivalent to 11,076.942 and 57,982.297 tonnes. These are different component classes, not quantities of raw Canadian-origin GOES. ^f4
- Census defines origin as the country where goods were "mined, grown, or manufactured" or substantially transformed (Country of Origin, [International Trade Definitions](https://www.census.gov/foreign-trade/reference/definitions/index.html)). As of 2026-10-18; original agency definition. A component's customs origin therefore does not, by itself, identify the mill country of its steel input. ^f5

## Views

No forecast or factory-capacity assessment is contained in this extract.

## Summary

The retained series distinguish four raw grain-oriented silicon-electrical steel codes from laminations, stacked cores and wound cores. All tables below use general imports, which measure physical arrivals; the full snapshot separately preserves imports for consumption. These flows must not be added. For raw GOES, the consumption totals are 35,173.779 tonnes in 2024 and 19,820.593 in 2025, versus general-import totals in Fact 2. January-August 2026 raw quantities coincide across the two flows. For 2026 laminations, consumption mass is 16,873.754 tonnes versus general imports of 16,896.384; stacked-core masses coincide, and wound-core consumption mass is 38,870.164 versus 38,870.255 tonnes general.

The January 2025 reporting change is decisive for historical comparison: 2024 component counts and customs values exist, but the second-quantity zero placeholders do not establish zero imported mass. No conversion from pieces or dollar values into tonnes is attempted. HTS width/thickness distinctions also do not recover magnetic grade, guaranteed loss, permanent domain refinement, qualification to an OEM's design, or transformer MVA capacity.

## Key numbers: general imports in metric tonnes

2024 and 2025 are calendar years; 2026 is January-August only. Zero means no positive quantity in the returned complete-country selection; NA means the kilogram field was not required for that period. Countries with zero mass in every covered year are omitted. Each code is kept separate; no raw-plus-processed total is presented.

| HTS-10 | Class | 2024 | 2025 | 2026 Jan-Aug |
|---|---|---:|---:|---:|
| 7225110000 | Raw GOES, width 600 mm or more | 22,649.532 | 10,176.040 | 4,817.650 |
| 7226111000 | Raw GOES, width 300 mm to less than 600 mm | 4,049.528 | 3,792.016 | 4,313.179 |
| 7226119030 | Raw GOES, width below 300 mm, thickness at most 0.25 mm | 4,420.636 | 2,707.953 | 3,741.008 |
| 7226119060 | Raw GOES, width below 300 mm, other thickness | 4,945.787 | 3,256.874 | 5,519.285 |
| 8504909634 | Laminations for incorporation into stacked cores | NA | 27,693.507 | 16,896.384 |
| 8504909638 | Stacked cores for incorporation into transformers | NA | 20,444.501 | 16,762.683 |
| 8504909642 | Wound cores for incorporation into transformers | NA | 85,171.064 | 38,870.255 |

### 7225110000: Raw GOES, width 600 mm or more

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Austria | 0.000 | 1.162 | 0.000 |
| Brazil | 202.035 | 1,160.827 | 457.804 |
| Canada | 0.000 | 5.066 | 0.000 |
| China | 49.079 | 58.149 | 0.000 |
| Czechia (Czech Republic) | 1,983.672 | 1,194.490 | 0.000 |
| Italy | 24.691 | 10.304 | 0.604 |
| Japan | 5,099.675 | 3,700.642 | 2,269.115 |
| Poland | 138.828 | 271.025 | 67.003 |
| South Korea | 15,151.050 | 3,773.880 | 2,022.000 |
| Sweden | 0.502 | 0.495 | 1.124 |
| **World** | **22,649.532** | **10,176.040** | **4,817.650** |

### 7226111000: Raw GOES, width 300 mm to less than 600 mm

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Canada | 8.434 | 10.226 | 0.000 |
| France | 0.000 | 0.000 | 0.534 |
| Germany | 0.000 | 0.000 | 136.451 |
| Japan | 3,791.920 | 3,736.528 | 4,176.194 |
| Mexico | 228.088 | 30.823 | 0.000 |
| Poland | 20.720 | 10.003 | 0.000 |
| Sweden | 0.366 | 4.436 | 0.000 |
| **World** | **4,049.528** | **3,792.016** | **4,313.179** |

### 7226119030: Raw GOES, width below 300 mm, thickness at most 0.25 mm

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Canada | 437.283 | 25.987 | 0.000 |
| China | 100.685 | 0.000 | 9.870 |
| Germany | 663.793 | 635.142 | 1,900.965 |
| India | 2.754 | 0.000 | 0.000 |
| Japan | 3,120.034 | 1,888.902 | 1,825.379 |
| Mexico | 46.145 | 0.705 | 0.000 |
| Poland | 35.640 | 1.966 | 0.000 |
| South Korea | 12.018 | 137.604 | 0.000 |
| Sweden | 2.284 | 17.647 | 4.794 |
| **World** | **4,420.636** | **2,707.953** | **3,741.008** |

### 7226119060: Raw GOES, width below 300 mm, other thickness

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Brazil | 0.000 | 0.000 | 7.774 |
| Canada | 166.925 | 97.284 | 87.784 |
| China | 237.222 | 146.313 | 68.353 |
| Germany | 25.609 | 4.220 | 0.000 |
| India | 45.910 | 39.169 | 0.000 |
| Japan | 3,808.581 | 2,550.619 | 5,042.864 |
| Mexico | 183.312 | 194.670 | 186.065 |
| Poland | 478.228 | 218.918 | 95.647 |
| South Korea | 0.000 | 3.556 | 30.798 |
| Sweden | 0.000 | 2.125 | 0.000 |
| **World** | **4,945.787** | **3,256.874** | **5,519.285** |

### 8504909634: Laminations for incorporation into stacked cores

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Belgium | NA | 0.000 | 39.200 |
| Canada | NA | 11,076.942 | 8,405.479 |
| China | NA | 202.414 | 136.320 |
| France | NA | 0.056 | 0.000 |
| Germany | NA | 12.609 | 0.036 |
| India | NA | 1,459.182 | 245.376 |
| Italy | NA | 1,877.200 | 751.273 |
| Malaysia | NA | 74.950 | 0.000 |
| Mexico | NA | 12,188.724 | 7,078.369 |
| Philippines | NA | 310.871 | 3.804 |
| Poland | NA | 14.822 | 0.000 |
| South Korea | NA | 0.050 | 94.112 |
| Taiwan | NA | 183.336 | 3.579 |
| Tunisia | NA | 0.000 | 0.002 |
| Turkey | NA | 276.768 | 138.834 |
| Vietnam | NA | 15.583 | 0.000 |
| **World** | **NA** | **27,693.507** | **16,896.384** |

### 8504909638: Stacked cores for incorporation into transformers

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Austria | NA | 0.000 | 0.086 |
| Bulgaria | NA | 1.317 | 286.793 |
| Canada | NA | 3,086.370 | 2,184.671 |
| China | NA | 4,262.581 | 1,838.766 |
| Costa Rica | NA | 0.004 | 0.005 |
| Czechia (Czech Republic) | NA | 0.029 | 0.000 |
| France | NA | 0.655 | 0.080 |
| Germany | NA | 23.007 | 120.401 |
| India | NA | 180.359 | 146.733 |
| Italy | NA | 1,259.614 | 698.698 |
| Japan | NA | 3.132 | 0.738 |
| Mexico | NA | 10,569.944 | 9,305.426 |
| Philippines | NA | 0.000 | 0.200 |
| Poland | NA | 2.194 | 0.000 |
| South Korea | NA | 821.303 | 2,085.948 |
| Switzerland | NA | 0.000 | 7.530 |
| Taiwan | NA | 154.535 | 0.000 |
| Turkey | NA | 79.001 | 77.385 |
| Vietnam | NA | 0.456 | 9.223 |
| **World** | **NA** | **20,444.501** | **16,762.683** |

### 8504909642: Wound cores for incorporation into transformers

| Country of origin | 2024 tonnes | 2025 tonnes | 2026 Jan-Aug tonnes |
|---|---:|---:|---:|
| Austria | NA | 8.582 | 0.000 |
| Brazil | NA | 2.043 | 0.000 |
| Bulgaria | NA | 189.333 | 8.880 |
| Canada | NA | 57,982.297 | 28,274.663 |
| China | NA | 178.252 | 623.678 |
| France | NA | 0.268 | 0.094 |
| Germany | NA | 2.746 | 12.478 |
| Hungary | NA | 0.000 | 0.048 |
| India | NA | 102.943 | 97.045 |
| Indonesia | NA | 0.011 | 0.000 |
| Israel | NA | 2.218 | 7.708 |
| Italy | NA | 16.050 | 8.588 |
| Japan | NA | 194.076 | 67.575 |
| Malaysia | NA | 1.304 | 0.000 |
| Mexico | NA | 26,351.474 | 9,675.807 |
| Netherlands | NA | 0.070 | 0.000 |
| Norway | NA | 0.000 | 0.300 |
| Sri Lanka | NA | 0.000 | 1.410 |
| Switzerland | NA | 0.007 | 0.000 |
| Taiwan | NA | 137.132 | 82.788 |
| Thailand | NA | 2.196 | 8.201 |
| United Kingdom | NA | 0.062 | 0.989 |
| Vietnam | NA | 0.000 | 0.003 |
| **World** | **NA** | **85,171.064** | **38,870.255** |

### 2024 processed-component quantities actually available

The first quantity is pieces, not tonnes. World general imports: laminations 147,948,496 pieces; stacked cores 7,046,126; wound cores 8,787,467. Corresponding customs values are $71,884,845, $61,922,028 and $389,758,168. Country rows are retained in the full snapshot. No average piece weight is assumed.

## Methods and limits

- Raw HTS-10 codes: 7225110000, 7226111000, 7226119030, 7226119060. Processed codes: 8504909634, 8504909638, 8504909642. Current code definitions and units checked at https://hts.usitc.gov/ (public search service); none of these seven codes is a high-permeability or domain-refinement grade identifier. 8504909646 (other transformer parts) and the much broader 850490 total are excluded. Old 85049095 predecessors were initially tested, but are not added to 2024-2026 figures.
- Exact returned cells were parsed by code, country, year and quantity label. Country sums were checked against independent world-aggregate queries for both flows in 2024/2025; 2025 and 2026 general-import country sums also equal independent sums of monthly world data. No suppressed numerical cells were found in these selected responses.
- An initial fullYears request including incomplete 2026 returned zero placeholders for that year. Those cells were rejected. The retained 2026 numbers come from explicit 01/2026-08/2026 queries and reconcile with eight monthly columns. The annual-format response misleadingly labels its 2026 column January_to_december_year_2026; the request dates, metadata and matching monthly query establish actual January-August coverage.
- These are gross border flows. Adding raw steel, laminations, stacked cores and wound cores would not produce a reconciled unique steel-supply quantity: processing, re-export/re-import, returns, production losses, inventories and material composition require a separate material-flow account. Cores need not all be GOES. Finished-transformer steel is outside the extract.
- Freight/shipping-weight fields are not substituted for the customs commodity quantity. No conversion to qualified available steel, domestic consumption, factory capacity, emergency availability or finished-transformer output is made.
- The permanent full-text snapshot embeds the successful requests and preserves original kg, count and dollar cells.
