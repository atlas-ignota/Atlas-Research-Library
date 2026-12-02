---
type: source
kind: report
title: "Comments of the Edison Electric Institute, the American Public Power Association, the Large Public Power Council, the National Rural Electric Cooperative Association, and the Electric Power Supply Association on Internal Network Security Monitoring"
author: ["Edison Electric Institute","American Public Power Association","Large Public Power Council","National Rural Electric Cooperative Association","Electric Power Supply Association"]
issued: 2022-03-28
publisher: "Federal Energy Regulatory Commission eLibrary"
link: "https://elibrary.ferc.gov/eLibrary/filelist?accession_number=20220328-5293"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power internal network monitoring standards"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Comments of the Edison Electric Institute, the American Public Power Association, the Large Public Power Council, the National Rural Electric Cooperative Association, and the Electric Power Supply Association on Internal Network Security Monitoring

**Provenance.** Original 31-page RM22-3-000 joint comment, public accession 20220328-5293. Recovered through FERC's public eLibrary API after the browser returned a JavaScript shell. Read the scope and storage-cost passages in native-PDF extracted text; a reading sub-agent read the complete filing. Distinct from the coalition's 2024 approval-stage comments.

**Who is behind it.** A coalition of investor-owned, public-power, cooperative and competitive-supply associations whose members would implement the control. It advocates risk prioritization and compliance flexibility. Cost scenarios are advocacy examples without itemized vendor bids or audited expenditures.

## Facts

- The coalition requested high-impact and "medium-impact BES Cyber Systems at control centers for now" (p. 2), rather than every medium-impact system; it opposed adding all lows or a subset at this stage (pp. 9–11,24–27). As of March 28, 2022; original scope request, only partly accepted by Order 887. ^f1
- Its hypothetical EMS continually capturing 10 gigabits/second supposedly generates 1.7 petabytes/day, costing $17,000/day at $0.01/GB and "over $18 million over the typical three-year time between audits" for one BES Cyber System (pp. 21–22). As of March 28, 2022; original scenario, not actual expenditure or a cost estimate of the eventually adopted standard. ^f2
- On the stated "10 gigabits" throughput, 10×10^9 bits/sec ×86,400 sec ÷8 equals 108×10^12 bytes/day, or 108TB/0.108PB decimal; it does not yield 1.7PB/day. The filing supplies no multiplier explaining the roughly 15.7-fold discrepancy (pp. 21–22). As of October 15, 2026; researcher's dimensional-arithmetic check of the source's assumptions, not an independent engineering quote. ^f3

## Views

- The coalition warns that universal capture and retained compliance evidence would crowd out useful segmentation/security work, overwhelm scarce analysts and require topological changes, cabling, power, cooling and months of tuning (pp. 19–23). It prefers strategic collection points and contextual data over all packets. ^v1

## Summary
This is the strongest numerical cost claim located in the direction-stage record, and one of the easiest to misuse. The greater-than-$18m figure comes from a hypothetical continuously busy 10Gb/s EMS and three years of retaining every packet for audit. It is not the price of a sensor, a utility program or CIP-015's eventual risk-based data selection and anomalous-data retention. The scenario's throughput-to-storage calculation also appears substantially overstated on its own assumptions.

The comment is nevertheless useful political evidence. The associations supported starting with the most critical control-center environments while raising procurement, staffing, outage and evidence burdens that could make a wider requirement operationally difficult. Order 887 did not fully accept that position: it covered medium-impact systems with ERC beyond control centers, but excluded medium systems without ERC and deferred low-impact coverage. Later drafting permitted selective network feeds and retention, addressing a different problem than the unlimited-capture hypothetical.

The right transfer is to anticipate a concrete claim about how literal compliance could balloon. A survivability standard should state the engineering/security outcome, its covered dependencies and reasonable evidence requirements, then test the claimed cost against that actual specification. Neither accepting nor dismissing this example yields a defensible national survivability budget.

## Key numbers

- Claimed 10Gb/s →1.7PB/day →$17,000/day →>$18m/three years for one BES Cyber System (pp. 21–22).
- Arithmetic check: 10Gb/s →108,000GB/day decimal; at the filing's hypothetical $0.01 per new GB, $1,080/day, about $1.183m for 1,095 days before any additional costs. This corrects throughput arithmetic only; it is not a realistic full storage/INSM budget.

## Methods and limits
Unrepresentative hypothetical, price unit/time basis underspecified, no bill of materials or measured benefits. Do not extrapolate nationwide. Source's other cost claims are qualitative; the full final requirement must be read before judging whether a hypothetical compliance burden is required.
