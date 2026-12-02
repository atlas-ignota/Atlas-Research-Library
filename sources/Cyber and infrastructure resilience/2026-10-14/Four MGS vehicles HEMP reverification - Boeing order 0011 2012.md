---
type: source
kind: dataset
title: "HEMP reverification, HCI inspection and PCI testing of four MGS vehicles: Boeing delivery order 0011"
author: ["U.S. Department of the Treasury", "U.S. Department of the Air Force"]
issued: 2012-09-12
publisher: "USAspending.gov"
link: "https://www.usaspending.gov/award/CONT_AWD_0011_9700_FA820412D7001_9700"
report-number: "FA820412D7001 / delivery order 0011"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["HEMP hardening standards, decay and cost"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Four MGS vehicles: HEMP reverification order 0011

**Provenance.** Primary federal award and transaction records retrieved from the [USAspending award API](https://api.usaspending.gov/api/v2/awards/CONT_AWD_0011_9700_FA820412D7001_9700/) and the transactions API (POST `/api/v2/transactions/`, award_id 272974346, page 1, limit 100). Found in a DoD-only search for HEMP awards, then checked against every returned transaction. Economic-field and transaction snapshots are in the session downloads; no invoice or test report was obtained.

**Who is behind it.** Treasury publishes agency-reported contract records. The Air Force bought the work from Boeing under its Little Mountain testing vehicle. This is authoritative evidence of recorded federal obligations and the recorded scope; it is not an independent technical evaluation or an audited invoice for completed tests. The supplier did not supply the price to this research pass.

## Facts

- The recorded work includes reverification, inspections and PCI for a four-vehicle batch: "FOUR MOBILE GROUND SYSTEM (MGS) VEHICLES" (award `description`). The full description also names HEMP reverification, hardness configuration item inspection and pulse current injection testing. As of the 2026-10-14 API retrieval; original agency-reported award record. ^f1
- The original 2012-09-12 action committed $674,123: "federal_action_obligation":674123.0 (transactions, modification `0`). As of that action; original transaction record. ^f2
- The 2017-06-12 action is explicitly "CLOSE OUT" and releases $86,789.04: "federal_action_obligation":-86789.04 (transactions, modification `1A`). Current net award obligations are $587,333.96; award `base_exercised_options` and `base_and_all_options` remain $674,123. As of the 2026-10-14 retrieval; original award/transaction records. ^f3
- The pricing classification is "COST PLUS FIXED FEE" (award `latest_transaction_contract_data.type_of_contract_pricing_description`), and Boeing is the recipient. As of the 2026-10-14 retrieval; original award record. ^f4

## Views

- No contractor or government assessment of cost efficiency, success or test adequacy is supplied in these records. No performance report was read. ^v1

## Summary

This is the strongest quantity-bearing recurring-test cost anchor located in this pass. The Air Force originally obligated $674,123 for HEMP reverification, HCI inspection and pulse-current-injection testing of four mobile ground-system vehicles. At a transaction explicitly marked closeout, it released $86,789.04, leaving $587,333.96 in net obligations. Unlike an aggregator's single current dollar amount, the transaction chain reveals both the original commitment and the later release.

Dividing the batch evenly gives $168,530.75 per vehicle at original commitment, or $146,833.49 per vehicle using net obligations after closeout. These are researcher allocations, not quoted CLIN prices. If an equivalent batch were repeated every seven years, the undiscounted reserve would be $24,075.82 or $20,976.21 per vehicle-year respectively, in the original nominal dollars. That conditional calculation does not establish that this particular fleet followed a seven-year schedule, and it does not adjust old prices into 2026 dollars.

The work is broader than one shielding measurement: inspections and PCI are explicitly bundled with reverification. The record does not say which MIL-STD edition governed the work, how large the vehicles were, how many protected volumes or penetrations they had, what repairs were included, or whether each vehicle corresponds to one ISO shelter. Net obligations after closeout are a better observed procurement anchor than a marketing estimate, but still do not prove actual final disbursement or a successful qualification outcome.

## Key numbers

- Four vehicles: award description, fact f1.
- $674,123 original obligation; $86,789.04 released at closeout; $587,333.96 net obligations: transaction modifications `0` and `1A`, facts f2–f3.
- Researcher arithmetic: $587,333.96 / 4 = $146,833.49 per vehicle; / 7 = $20,976.21 per vehicle-year for a hypothetical seven-year repeat. Original-commitment equivalent: $674,123 / 4 / 7 = $24,075.82. Neither is a contractual unit price.

## Methods and limits

- Checked the award API against both transactions, including the closeout release. A transaction's funding release is not necessarily a reduction in delivered scope.
- Cost-plus-fixed-fee order; no invoice, CLIN breakout, qualification certificate or test report. No verified Part 2 compliance or observed seven-year cycle.
- Values are nominal dollars attached to the historical order, not inflation-adjusted estimates or forecasts of a 2026 procurement.
