---
type: source
kind: dataset
title: "Delta HEMP verification of four UGNT shelters and full verification of one: FA820724F0026"
author: ["U.S. Department of the Treasury", "U.S. Department of the Air Force"]
issued: 2024-05-23
publisher: "USAspending.gov"
link: "https://www.usaspending.gov/award/CONT_AWD_FA820724F0026_9700_FA820717D0001_9700"
report-number: "FA820724F0026"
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

# UGNT shelter HEMP verification: FA820724F0026

**Provenance.** Primary [USAspending award API](https://api.usaspending.gov/api/v2/awards/CONT_AWD_FA820724F0026_9700_FA820717D0001_9700/) and three transactions, retrieved 2026-10-14 (transactions API POST, award_id 298450531). A budget-reading worker found the order in a contractor index; the parent then read the government records and transaction history.

**Who is behind it.** Treasury publishes Air Force contract data. Boeing performs the work under FA820717D0001. These are financial/administrative records, not independent verification of technical performance. The index's $315,151 figure is only the current net obligation, not the original award commitment.

## Facts

- The scope is explicitly mixed: "PERFORM DELTA HEMP VERIFICATION TESTING ON FOUR UGNT SHELTERS AND FULL HEMP VERIFICATION TESTING ON ONE UGNT SHELTER." (award and transactions `description`). As of the 2026-10-14 retrieval; original agency-reported records. ^f1
- The original 2024-05-23 action obligated $559,151: "federal_action_obligation":559151.0 (modification `0`). The 2024-08-01 modification adds zero funding. As of those actions; original transactions. ^f2
- A 2026-03-17 modification releases $244,000: "federal_action_obligation":-244000.0 (modification `P00002`, labelled "SUPPLEMENTAL AGREEMENT FOR WORK WITHIN SCOPE"). Current net obligations are $315,151; both contract-value fields remain $559,151. As of the 2026-10-14 retrieval; original award and transaction records. ^f3
- The order uses "COST PLUS FIXED FEE" pricing (award contract-data field). As of retrieval; original record. ^f4

## Views

- No assessment of delivered test success or explanation of the funding release is supplied by the government record. ^v1

## Summary

This 2024 order supplies a modern price anchor for a specifically counted shelter verification package: four delta verifications and one full verification. The original obligation was $559,151. A later $244,000 release reduced net obligations to $315,151, while the award's base/exercised and all-options value fields still report $559,151. A secondary listing that calls $315,151 the contract price hides that distinction.

The five shelters did not receive five identical full tests. The record contains no CLIN allocation between delta and full verification, and no explanation of what changed or what was ultimately delivered. Dividing either amount by five would produce only a blended arithmetic average; it would not price one complete test. Nor is this explicitly a periodic reverification order. It therefore cannot support a claim that a seven-year retest costs $63,030 per shelter, or that full qualification of one shelter costs $559,151.

The military context and explicit shelter counts make this stronger evidence than a vendor range for a Faraday box. Its useful message is that government buys shelter verification as a separately funded package with substantial scope variation. The acceptance price of a shelter construction contract and the later operational verification budget must be checked separately. The exact applicable HEMP standard and delivered qualification results were not accessible in the records read here.

## Key numbers

- Four delta verifications plus one full verification: fact f1.
- $559,151 original obligation; $244,000 later release; $315,151 current net obligations: facts f2–f3.
- No per-full-test or per-seven-year-test price is derivable without a breakout of the mixed work.

## Methods and limits

- Read all three transactions and checked original commitment against current award totals.
- No test plan, invoice, CLIN price allocation or completion certificate. A funding release is not proof of an equally large cost saving or unchanged delivered scope.
- Explicit verification rather than a confirmed recurring seven-year reverification. No explicit MIL-STD-188-125-2 certification in the financial record.
