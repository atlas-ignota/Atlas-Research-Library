---
type: source
kind: report
title: "Transmission Cost Estimation Guide for MTEP26 and Supplemental Cost Tables"
author: ["Midcontinent Independent System Operator"]
issued: 2026-06-10
publisher: "MISO"
link: "https://cdn.misoenergy.org/MISO%20Transmission%20Cost%20Estimation%20Guide%20for%20MTEP26337433.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Utility resilience project budgets and spending evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MISO MTEP26 transmission cost guide and workbook

**Provenance.** Primary planning guide, final June 10, 2026 edition, with [current companion workbook](https://cdn.misoenergy.org/MISO%20Transmission%20Cost%20Estimation%20Workbook%20for%20MTEP26547535.xlsx), indexed by MISO as updated June 5. Found by following MTEP guidance into MISO's public document-search API after the superseded MTEP25 URL returned 403. Read guide pp. 1–7 and 11–17 and workbook Instructions and relevant Cost Guide Tables cells directly. The March 11 redline is a draft of this edition; no costs below come from that draft.

**Who is behind it.** Regional transmission operator estimating alternatives for transmission planning, drawing on staff experience, vendors and owner feedback. A primary institutional estimate, without invoices or an independent cost audit. It expressly disclaims guaranteed accuracy.

## Facts

- Currency is "2026 U.S. dollars" (guide p. 1); most cost categories were escalated 4% from 2025. Original MISO assumptions, as of June 2026. ^f1
- The panel denominator is "one relay panel" (p. 13). Workbook Table 2.3-10, C416:J417: material $62,602.79 and installation $125,205.57 at every listed voltage, 69–765 kV. Their sum is $187,808.36 per installed panel. Procurement includes devices and internal wiring; installation includes placement, field connections and inter-panel wiring. Original planning rates, June 2026. ^f2
- For the enclosure, "Relay panels are considered separately." (p. 13). Table 2.3-9, C408:G412 gives $385,245.99 enclosure material/installation, $128,415.33 battery/charger, $128,415.33 communications, $141,256.86 station service and $30,285.97 foundation. Sum: $813,619.49 at 69–230 kV, excluding relay panels. ^f3
- At 345–765 kV the enclosure basis includes "redundant batteries and chargers" (p. 13). H408:J412 instead gives $770,491.98 enclosure, $256,830.66 batteries/chargers, $192,623.00 communications, $166,939.93 station service and $60,571.95 foundation; sum $1,447,457.51 before panels. Guide assumes about 500 square feet at lower voltages and 1,000 at 345 kV and above. Original June 2026 assumptions. ^f4
- Breaker "Installation" is only one cost category (p. 12). Table 2.3-2 includes material, installation, connections and foundation separately. Summing those rows gives $116,823.80 at 138 kV, $563,838.09 at 345 kV and $2,172,039.11 at 765 kV per breaker, without project adders. ^f5
- Removal is priced "equivalent as the cost of removal" to installation for the affected equipment (p. 12). The guide separately provides project-management 5.5%, A&G 1.5%, engineering/environmental/testing/commissioning 3% of project cost (p. 7), contingency and AFUDC. AFUDC is 7.5% of project cost plus contingency (p. 6); exploratory workbook roll-ups include 30% contingency and 7.5% AFUDC (row 661). Original June 2026 methodology. ^f6

## Views

- MISO cautions against using exploratory rates to select regular-cycle solutions without scoped estimates and owner discussion (pp. 2, 17). It reasons that generic assumptions lack project detail; no probabilistic confidence is offered. ^v1

## Summary

The current workbook offers a reproducible conventional protection-and-control cost basis. It changes an important older assumption: relay-panel cost is uniform across voltage classes, while the higher-voltage control enclosure and station batteries have larger specified scope. A single voltage-escalated panel price taken from an older guide should therefore not be described as MISO's current rate.

**Library interpretation:** compare the pitch's $0.5M–$1.7M with an explicit bill of work. Two new panels total about $0.376M; four about $0.751M. An enclosure package plus two panels totals about $1.189M below 345 kV or $1.823M at 345 kV and above; four panels raise those partial subtotals to $1.565M and $2.199M. These are illustrative sums, not MISO's forecast for the pitch. They exclude extra cable/trench/site work, removal, overheads, contingency and financing. Some field wiring is already embedded in panel installation, so a bespoke estimate must avoid double counting.

The lower pitch range can accommodate a limited panel intervention using sound existing buildings, station DC and breakers. It is not a demonstrated allowance for wholesale replacement of a high-voltage control house and several panels. Conversely, normal numerical relay replacement is a different product from a fixed-function independent trip channel. These rates do not establish either the hardware or the qualified engineering cost of that channel.

## Key numbers

- Installed panel: $187,808; lower-/higher-voltage enclosure component subtotals: $813,619/$1,447,458 (Facts f2–f4; rounded to dollars).
- A breaker is not a relay: about $0.117M/$0.564M/$2.172M for the selected 138/345/765 kV component subtotals (f5).

## Methods and limits

Workbook XML shared strings and cached numerical cell values were read directly; no recalculation of source formulas was needed. Dollar subtotals were independently summed from unrounded cached values, then rounded. Whole-project percentages have their stated project-cost denominator; do not simply apply them to a partial subtotal and label it a MISO estimate. No purchase, bid, as-built retrofit, cyber-independence qualification or generator-unit price is reported.
