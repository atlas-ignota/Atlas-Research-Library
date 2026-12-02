---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Consent Order: Morgan Stanley Bank, N.A. and Morgan Stanley Private Bank, N.A."
author: ["Office of the Comptroller of the Currency"]
issued: "2020-10-08"
publisher: "U.S. Department of the Treasury, Office of the Comptroller of the Currency"
link: "https://www.occ.gov/static/enforcement-actions/ea2020-058.pdf"
report-number: "2020-058; AA-EC-20-66"
license: "U.S. federal government work"
tier: 1
---

# Morgan Stanley: OCC decommissioning consent order (2020)

**Provenance.** Original eight-page consent order, read alongside [OCC release 2020-134](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-134.html). Full text: Morgan Stanley - OCC decommissioning consent order 2020 - Full text. Related later record: [[Morgan Stanley Smith Barney - SEC device disposal order 2022]].

**Who is behind it.** Federal bank supervisor acting against two Morgan Stanley banks. The banks neither admit nor deny the findings. This is a settled supervisory action, without a public device-forensics appendix.

## Facts

- The banks failed to oversee decommissioning of "two Wealth Management business data centers" in 2016, including vendor selection, subcontractor risks, performance monitoring and customer-data inventory (Article II(1), p.2). Original OCC findings, issued October 8, 2020. This is not a count of exposed drives. ^f1
- In 2019 there were "similar vendor management control deficiencies" concerning WAAS devices (Article II(2), p.2). Original findings; no device or recovered-record count supplied. ^f2
- For 2016 the banks notified potentially affected customers "at the OCC’s direction"; notification for the 2019 incident was voluntary (Article II(3), p.2). Original findings as of October 2020; no exact notification date or discovery-to-notification interval given here. ^f3
- The order imposes a "total amount of sixty million dollars ($60,000,000)" payable on execution (Article III(1), p.3). OCC signature is dated October 8, 2020 (p.6); bank directors signed October 5–6 (pp.7–8). Original legal disposition; issuance and directors' signatures have different dates. ^f4

## Views

- OCC characterizes the deficiencies as unsafe or unsound practices forming a pattern, and noncompliance with information-security standards (Article II(5), p.3). This is the supervisor's legal assessment, without a numerical confidence claim. ^v1

## Summary

The order establishes a bank-regulatory penalty and identifies oversight failures in a 2016 datacenter retirement and a later WAAS retirement. Its focus is governance: hardware risks, subcontracting, vendor diligence, monitoring and an appropriate inventory of customer data. It also distinguishes regulator-directed notification from voluntary notification.

The order does not state how many drives were readable, how many devices reached outsiders, when a buyer discovered data, or whether fraud followed. Those details should be sourced to the SEC's later order rather than retroactively attributed to OCC. The two actions overlap factually but involve different regulated entities and legal frameworks; they are not independent observations of two unrelated disposal incidents.

## Key numbers

- Two datacenters in 2016; similar deficiencies in 2019; $60 million penalty (Article II–III).
- No quantified recovered-data or harmed-customer population.

## Methods and limits

Settled supervisory findings. No published sampling method, forensic images, complete device inventory or precise discovery clock.
