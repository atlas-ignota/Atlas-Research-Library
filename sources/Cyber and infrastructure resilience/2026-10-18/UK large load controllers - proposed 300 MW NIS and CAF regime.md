---
type: "source"
kind: "report"
title: "Large Load Controllers: Tier 1 Cyber Assessment Framework and associated guidance - consultation document"
author: ["Department for Energy Security and Net Zero"]
issued: "2026-06-23"
publisher: "GOV.UK"
link: "https://www.gov.uk/government/consultations/large-load-controllers-tier-1-cyber-assessment-framework-and-associated-guidance/large-load-controllers-tier-1-cyber-assessment-framework-and-associated-guidance-consultation-document-accessible-webpage"
license: "Open Government Licence v3.0, except where otherwise stated"
tier: 2
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability", "Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Large Load Controllers: Tier 1 Cyber Assessment Framework and associated guidance - consultation document

**Provenance.** Read the official consultation, especially timeline and §§3.1-3.3/annex scope. Cross-checked [government factsheet](https://www.gov.uk/government/publications/cyber-security-and-resilience-network-and-information-systems-bill-factsheets/large-load-controllers) and [Parliament bill tracker](https://bills.parliament.uk/bills/4035) (delegate reading). As of 18 October 2026 these are proposals tied to a bill and subsequent regulations, not an already operative 300 MW designation rule.

**Who is behind it.** DESNZ's primary policy/design consultation, informed by NESO on the threshold. It describes intended coverage and assurance, not observed security performance or proof of grid tolerance.

## Facts

- The proposed threshold is at least 300 MW of "combined maximum electrical capacity" of relevant appliances under control (§3.3); appliance location must be GB. This is rated potential authority, not mean consumption or a measured synchronized step. Original June 2026 proposal. ^f1
- Government explains the threshold concerns compromise when the grid is "already in a vulnerable state" (§3.3). This rationale is not a guarantee that sub-300-MW disturbances are harmless, nor that every larger step causes failure. Original policy assessment, June 2026. ^f2
- The consultation expects Royal Assent in "Spring 2027" (Timeline), subject to Parliament. Original expectation, June 2026; no enactment date is claimed here. ^f3
- It anticipates legislation in force around "Autumn 2027" (Timeline), a separate prospective endpoint from Royal Assent. Original expectation, June 2026. ^f4
- Proposed full-profile maturity is "year end 2029" (Timeline), with a grace period. This is another proposed endpoint, not the commencement of the underlying bill. Original proposal, June 2026. ^f5
- Proposed scope excludes manufacturers performing purely local optimization and "manufacturers sending firmware updates" without relevant load control (§3.1); supply-chain expectations can still apply through a covered controller. Original proposed scope, June 2026. ^f6

## Views

- DESNZ proposes NIS/CAF assurance for large controllers and a licensing/assurance route for smaller domestic/small-commercial controllers. It reasons aggregate authority merits different security requirements. The rated-capacity threshold is administrative risk targeting, not a validated physical safety limit. ^v1

## Summary

This is the clearest current primary source on the proposed organizational counterpart to device rules. It defines potential electrical authority across an appliance portfolio and includes active intermediaries, rather than only the endpoint appliance. Its broad rated-capacity denominator can exceed actual dispatchable load. Scope exclusions for manufacturer/local optimization and firmware-only functions are material to consumer-device compromise scenarios.

The legal stages remain separate: bill passage, secondary legislation, designation and eventual assurance maturity. The dates quoted are the consultation's expectations. They should not be merged into an existing duty or treated as an engineering claim about how much load GB can absorb.

## Key numbers

300 MW aggregate rated capacity: f1; proposed timeline endpoints: f3-f5. No total-grid-demand denominator or safe-step calculation is provided for this policy threshold.

## Methods and limits

Primary proposed policy and scope definitions, not enacted-law or compliance evidence. No field experiment or published operator threshold derivation.
