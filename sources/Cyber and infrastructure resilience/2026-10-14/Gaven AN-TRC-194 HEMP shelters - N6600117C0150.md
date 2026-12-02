---
type: source
kind: dataset
title: "Gaven AN/TRC-194 HEMP shelter production, integration and testing: N6600117C0150"
author: ["U.S. Department of the Navy", "U.S. Department of the Treasury"]
issued: 2017-09-11
publisher: "SAM.gov and USAspending.gov"
link: "https://www.usaspending.gov/award/CONT_AWD_N6600117C0150_9700_-NONE-_-NONE-"
report-number: "N6600117C0150 / solicitation N66001-17-R-0150"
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

# Gaven AN/TRC-194 HEMP shelters

**Provenance.** Primary [USAspending award](https://api.usaspending.gov/api/v2/awards/CONT_AWD_N6600117C0150_9700_-NONE-_-NONE-/), all 17 returned transactions (award_id 310965524), and the Navy's [2017-06-27 intent notice](https://sam.gov/opp/94c687a7ced221ff7307ef01a610da87/view), read through [SAM's notice API](https://sam.gov/api/prod/opps/v2/opportunities/94c687a7ced221ff7307ef01a610da87). The award's solicitation identifier N6600117R0150 directly matches the notice's title. Found by a parallel award reader; parent read the original records. No executed CLIN schedule was obtained.

**Who is behind it.** Navy SSC Pacific specified the equipment; Treasury publishes the agency's financial records. Gaven Shielding Services is the manufacturer. The notice describes a proposed woman-owned-small-business sole-source procurement. These are government records, not the manufacturer's marketing or independent technical certification.

## Facts

- The Navy sought to "produce, integrate, and test three (3) new" HEMP-compliant shelters for AN/TRC-194/EHF transportable-terminal equipment, together with "two (2) forklift capable pallets" for assembled antennas (SAM notice description, 2017-06-27). As of that notice; original procurement description, expressly anticipatory. ^f1
- Current obligations and both contract-value fields are $3,400,000; pricing is "FIRM FIXED PRICE" (award API `total_obligation`, `base_exercised_options`, `base_and_all_options`, pricing description). As of 2026-10-14 retrieval; original agency-reported financial record. ^f2
- Funding occurred in three actions: $1,250,000 on 2017-09-11, $1,250,000 on 2018-03-14, and $900,000 on 2019-11-26. The latter two are marked "EXERCISE AN OPTION" (transactions `0`, `P00004`, `P00012`). As of those actions; original transaction history. ^f3
- Several amendments say "RF TESTING OF SHELTER". The 2019-04-30 action extends a CLIN 13 milestone to 2019-09-30 "AT NO ADDITIONAL COST TO THE GOVERNMENT." (transaction `P00008`). As of that amendment; original record. ^f4

## Views

- The Navy says the antenna pallets will minimize set-up and teardown operations (notice description). No claimed cost saving is quantified. ^v1

## Summary

This is the strongest build-plus-testing package found in the award search. The 2017 Navy intent notice specified production, integration and testing of three new HEMP-compliant shelters to protect AN/TRC-194 equipment or future equipment, plus two forklift-capable antenna pallets. The matching Gaven contract is firm fixed price and totals $3.4 million in current obligations and exercised contract value. Its three funding actions show that $3.4 million includes exercised options, rather than an unexercised ceiling or a single initial payment.

Allocating the entire package across the three planned shelters gives about $1.133 million per shelter in nominal procurement dollars. That is an allocation of a bundle containing pallets and testing; it is not a bare-shelter price or an executed CLIN unit price. The public records do not show whether the three shelters were actually delivered, how the option periods map to them, or whether final operational verification was included. Amendment descriptions referring to RF testing corroborate some testing activity, but do not establish every MIL-STD test or a successful qualification result.

The specific shelter standard, revision and test procedures were not found in the public notice or financial record. An old Navy detailed-package route did not yield the executed specification. Compare it with the 2026 4EWS 20-foot shelter award only after allowing for the different contents and unresolved qualification scope. Neither establishes a seven-year maintenance cycle or periodic retest cost.

## Key numbers

- Three planned shelters plus two antenna pallets: fact f1.
- $1.25m + $1.25m + $0.90m = $3.40m exercised funding: facts f2–f3.
- Researcher bundle allocation: $3.40m / 3 = $1,133,333.33 per planned shelter, including shared scope. No delivered unit-price claim.

## Methods and limits

- Matched solicitation identifier across SAM and USAspending; read all 17 financial transactions.
- Proposal quantity is not an accepted-delivery count. No test results, certificate, executed CLIN prices or isolated acceptance/verification cost.
- No verified complete MIL-STD-188-125-2 qualification; contract dollars are historical nominal amounts.
