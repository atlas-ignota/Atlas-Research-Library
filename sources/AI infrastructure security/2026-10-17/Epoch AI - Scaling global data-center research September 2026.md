---
type: "source"
kind: "post"
title: "We're scaling our AI Data Centers research"
author: ["Bates Ramirez, Vanessa","Stewart, Elliot","Cottier, Ben"]
issued: "2026-09-16"
publisher: "Epoch AI"
link: "https://epoch.ai/latest/scaling-ai-data-centers-research"
accessed: "2026-10-17"
license: "Creative Commons Attribution"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# We're scaling our AI Data Centers research

## Provenance
Read the dated update, including chart-caption methodology from publisher web text and the helper snapshot. This is a separate publication about the existing [[AI data centers]] dataset, not a second dataset note. No DOI/arXiv identifier is supplied.

## Who is behind it
Epoch AI's own coverage assessment. Cottier leads its data-centre project; Stewart works in communications. The source gives their relevant software/AI and governance backgrounds. Epoch's lab/government contractual ties and equity interests are disclosed in the existing dataset note; this is not an external census audit.

## Facts
- At this September update, Epoch reports 86 sites and estimated 44% of global AI compute, versus 13 sites and 15% at launch: "86 data centers" (intro). Original model-based coverage claim, publication 2026-09-16. Not October's live facility count. ^f1
- Coverage divides operational-site H100-equivalents by estimated chips delivered to major customers "3 months earlier" (§How do we know). Delivered stock is extrapolated from 20.3 million H100e in Q4 2025 to 31.6 million by September 2026. Original model, not matched-register counting. ^f2
- Chart uncertainty uses "10,000 simulations" (chart captions), with 5th/95th percentiles over capacity/timing, deployment lag and chip-owner uncertainty. Reference date is September 9, 2026. Some owner comparisons are equal by construction, and values above 100% are possible. Original model disclosure. ^f3
- Country/owner gaps are explicit: China coverage is "9-31%"; much Microsoft and Amazon compute is uncaptured (§How do we know). Original estimate, September update; the range is not a facility recall interval. ^f4
- Colossus 2 is described as supporting about 950 MW of "IT power" (§New design). Original inferred infrastructure capacity at the update, not grid connection, metered demand or announced future buildout. ^f5

## Views
- Epoch intends to improve geographic coverage and says multi-customer public-cloud attribution makes its owner estimates harder (§How do we know). No confidence in complete facility discovery is claimed. ^v1

## Summary
This dated release explains the denominator behind Epoch's frequently repeated coverage percentages. Its 44% figure is a ratio of inferred operational-site compute to an independently constructed but uncertain chip-delivery stock estimate, with an assumed deployment delay. It is neither the fraction of all facilities found nor a match rate against operator lists or government registers. The September update's 86 sites must stay with its September observation date; subsequent dashboard counts are a different snapshot.

The Monte Carlo intervals represent specified model uncertainties. They can produce coverage above 100% and, for some owners, equal-by-construction estimates. These details prevent an apparent percentage from becoming a calibrated probability of detecting undeclared facilities. The China gap and public-cloud attribution gaps are especially material for any security application. The report also makes a concrete inferred IT-capacity claim for Colossus 2, about 950 MW, which must not be substituted for electricity actually drawn.

## Key numbers
- 86 sites, estimated 44% compute coverage, in the dated September release (f1).
- 20.3 million to 31.6 million H100e extrapolation, three-month lag, 10,000 simulations (f2–f3).
- China 9–31%; Colossus 2 about 950 MW IT capacity (f4–f5).

## Methods and limits
Coverage depends on both numerator and stock-model denominator. No observed missed-facility count, blinded discovery evaluation or government-register crosswalk is supplied. The model code is linked, but was not rerun. This report and [[AI data centers]] reuse the same underlying research and are not two independent confirmations.
