---
type: "source"
kind: "report"
title: "Frequently Asked Questions Regarding the Candidate NOTAM Contingency System"
author: ["Federal Aviation Administration"]
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/air_traffic/flight_info/aeronav/notams/media/Candidate_NOTAM_Contingency_System_FAQs.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Air traffic service outages and contingency readiness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Frequently Asked Questions Regarding the Candidate NOTAM Contingency System

**Provenance.** Five-page FAA contingency-system FAQ, found through the official NOTAM documentation and read in full. No issue date is printed. Its launch answer anticipates summer 2023, so this is prospective design guidance rather than proof of deployment on that date.

**Who is behind it.** FAA system owner describing its own fallback design, staffing, tabletop test and limitations. Operationally specific primary guidance; capability and reliability claims are not independently measured here.

## Facts

- The activation clock starts at a decision, not outage onset: "Users will be able to enter and retrieve candidate NOTAMs from the contingency system within one hour of the decision to activate" (activation question, p.1). A banner is expected within 15 minutes; decision time depends on the outage. As of undated FAQ accessed 19 October 2026; design/service objective, not measured incident recovery. ^f1
- Candidate issuance is constrained to experienced, trained FAA/contract personnel; ordinary airport and industry originators must call Flight Service (access question p.1; best-practices question p.3). "Only authorized FAA and contract personnel can create candidate NOTAMs" (p.1). As of the FAQ edition; original process specification, not normal self-service issuance capacity. ^f2
- The intended contingency operating period is **four hours**, based on engineering analysis of activation time for the primary system's disaster-recovery site (duration question p.2). The safety review recommended candidate conditions take effect within an **eight-hour window**: "candidate NOTAMs will only be issued for conditions effective within eight hours of the moment of issuance" (volume question p.2). As of FAQ; design assumptions, not observed outage durations or measured maximum throughput. ^f3
- Return to primary service requires manual reconciliation: "specialists will transfer candidate NOTAMs into the primary NOTAM system" (reconciliation response p.4). Duration depends on the number of candidates, ongoing issuance and specialists on duty. As of FAQ; original workflow, with no fixed maximum reconciliation time. ^f4
- Launch was an expectation: "The FAA anticipates declaring the Candidate NOTAM Contingency System ready for use in Summer 2023" (p.5). As of undated FAQ; not evidence of an actual launch date. A later February 2025 FAA operational statement reports contingency activation during an outage. ^f5

## Views

- FAA regards data-loss risk during reconciliation as low, based on office-level reconciliation processes and an additional USNOF completion check (p.4). It reports a tabletop exercise and cloud hosting (p.3), but gives no numeric reliability estimate, realistic load-test result or observed human-processing rate. ^v1

## Summary

The FAQ explains an interim distribution service that can bridge primary NOTAM-system failure while disaster recovery is activated. It is a distinct operational path, with restricted issuers, public retrieval, advisory notifications and manual return-to-primary reconciliation. The within-one-hour activation objective excludes the potentially variable decision period before activation. The four-hour intended use window comes from an engineering estimate about disaster recovery; it is not a guarantee that every recovery finishes in four hours.

Issuers need prior training, and airport operators normally issuing their own NOTAMs must instead call Flight Service. Candidate notices do not receive normal official NOTAM numbers. The document reports a tabletop test and data-reconciliation safeguards, while leaving throughput and reconciliation duration unquantified. Its summer 2023 readiness statement remains prospective; later operational use should be checked in incident records, rather than inferred from this FAQ.

## Key numbers

- Banner within 15 minutes and entry/retrieval within one hour after activation decision (p.1).
- Four-hour intended bridge; candidate conditions within eight hours (p.2).

## Methods and limits

Undated design FAQ; no incident log or measured performance study. Read with the NOTAM reading update in [[FAA Starship flights 7 and 8 - Mishaps airspace response and closure]] for subsequent agency-reported use. That existing note holds the same FAA General Statements archive URL, so it is extended rather than duplicated. The two sources do not prove identical software/configuration or the exact initial launch date.
