---
type: source
kind: report
title: "Mobile RAN power resilience: Technical Report and CFI Update"
author: ["Ofcom"]
issued: 2025-02-10
publisher: "Ofcom"
link: "https://www.ofcom.org.uk/siteassets/resources/documents/consultations/category-1-10-weeks/272921-resilience-guidance-and-mobile-ran-power-back-up/associated-documents/mobile-ran-power-resilience-technical-report-cfi-update.pdf?v=403602"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mobile RAN power resilience: Technical Report and CFI Update

**Provenance.** Public non-confidential report; read overview and modeling methods (§§4–5). Full text unavailable under library instructions: §1.7 says maps, figures and tables "should be considered to be confidential". This note uses public prose; redacted material was not reconstructed.

**Who is behind it.** UK regulator using operator information; operator-level details withheld, not an independent endurance trial.

## Facts

- Roughly one-fifth of mast sites have at least one-hour backup: "around 20% of all mast sites" (§1.8(a), p.4). Original model/report based on operator data collected October 2024. ^f1
- Six-hour backup exists at "far fewer (5%) sites" (§1.8(b), p.4). Original inventory aggregate, same data vintage. ^f2
- The geospatial model assumes "the user experience does not change" (§4.10(d), p.19), despite congestion uncertainty. Original modeling assumption, 2025. ^f3

## Views

- Ofcom identifies trade-offs between emergency calling, ordinary voice/data and backup investment; qualitative policy framing rather than a universal autonomy target. ^v1

## Summary

The report measures site power provision and models coverage under a nationwide power loss. Emergency-call availability and ordinary service are different endpoints.

Library inference: this is a useful template for an inventory but cannot be transferred numerically to US utilities. A census of restoration communications should specify a duration threshold, the required service and the actual endpoints. Mast percentages alone do not count independent working connections.

The scope of service matters as much as the surviving fraction. A mechanism that permits calls to an emergency number may not connect two restoration operators or deliver their telemetry. Verify the intended user-to-user service under loss of the usual provider before accepting emergency roaming as sufficient resilience.

Coverage models also need load assumptions. If surviving infrastructure takes additional users, the useful service may degrade despite an available signal. Narrower restoration task, test essential voice and limited data with the expected crews, operators and cross-sector participants. Record whether capacity relies on a public-network service shared with the affected population.

## Key numbers

- Duration thresholds and site shares: [[#^f1]]–[[#^f2]].

## Methods and limits

Operator inventory and geospatial modeling; premises proxy people, best-serving coverage data limit overlap analysis, congestion not modeled. UK-specific; no national utility independence count.
