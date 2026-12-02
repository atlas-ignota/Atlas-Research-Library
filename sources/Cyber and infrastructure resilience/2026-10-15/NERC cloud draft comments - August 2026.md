---
type: source
kind: report
title: "Project 2023-09: Comments Received on CIP-002-9, CIP-102-1, CIP-103-1, CIP-105-1 and CIP-113-1"
author: ["North American Electric Reliability Corporation"]
issued: 2026-08-25
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/projects/2023-09/informal-posting-2/comments-received.pdf"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power cloud services and shared responsibility"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Project 2023-09: Comments Received on CIP-002-9, CIP-102-1, CIP-103-1, CIP-105-1 and CIP-113-1

**Provenance.** Second informal round, July 8–August 21,2026; current project page dates posting of this compilation August 25. Read questions/counts, searched all text for actors/control/recovery/concentration, and read the cited entries in context; not a line-by-line reading of every response. All pages below are physical PDF pages. Official original retrieved; full republication permission was not established.

**Who is behind it.** Utilities, EEI, UTC, regional/ISO groups, compliance/security specialists and other interested participants. Providers' commercial capabilities are often described by their customers, which is not a provider submission. Text labeled CSA appears inside Cordell Briggs/UTC's response fields; the compilation does not establish a separate CSA signatory. Attribute that text to its recorded location, without inventing a standalone organizational filing.

## Facts

- The round records "50 sets of responses", approximately 135 people and 89 companies across eight segments (p. 1), for a July 8–August 21,2026 window. As of August 25,2026; original administrative record, not an approval vote. ^f1
- EEI's additional-comment entry names an attached errata spreadsheet, "2023-09 informal posting_errata type comments_EEI_2026.08.13.xlsx" (p. 367). As of this round; original reference. The spreadsheet itself was not recovered/read, so its contents are not covered by this note. ^f2

## Views

- **EEI, Tricia Bynum:** supports the parallel 100-series with on-premises transition optional (p. 14). Accepts SSPs but warns there is no minimum adequacy floor, while a prescribed minimum may encourage bare compliance (p. 37). Dominion and many other utilities endorse EEI; Duke supports the overall architecture (pp. 11,13–15). ^v1
- **UTC, Cordell Briggs:** opposes the separate suite and looser objectives, arguing they increase regional audit discretion and dependence on unregistered providers. Proposes environment-specific modernization of existing CIP for control/data centres, generation and transmission/distribution, retaining demonstrable technical controls (pp. 10,28,364–366). ^v2
- **MRO NSRF**, also endorsed by Manitoba Hydro and ATC: warns deleting/rephrasing Control Center identification can lose transmission owners with capability to control facilities but not formally performing TOP reliability tasks (pp. 226,231). This is a request to preserve authority-based coverage. ^v3
- **Tacoma Power, Jennie Wike:** seeks explicit minimum controls including access points, ingress/egress control, data protection and MFA (p. 266). **Hydro-Québec, Sandhya Vaidya:** seeks minimum test frequency, clearer internal monitoring and implementation/evidence responsibilities for provider-managed controls (p. 265). ^v4
- **SRP, Timothy Singh:** asks whether CIP-105 covers provider infrastructure beneath customer workloads; available audits and negotiable contracts may not satisfy it (pp. 259,348). Also asks how vendor remote access and the existing intermediate-system objective survive in the new architecture (pp. 363–364). ^v5
- **EEI** resists CIP-113's specified risk list and conversion of supply-chain plans to SSPs; wants coordination with Project 2025-06 and supports the exclusion of actual contract terms/vendor performance from R1 (pp. 283–284). **Duke, Misty Carneal** likewise considers R1.1 overly prescriptive, preferring cloud-risk additions to the NATF questionnaire and adaptable existing SCRM controls (pp. 288–289). **AEP, Jodi Yeary** supports the direction but asks reasonable documented assessment rather than compliance contingent on vendor willingness to disclose (p. 289). ^v6
- **Black Hills, Karen Timm:** says utility-level concentration assessment cannot see region-wide dependence and asks NERC-level attention (p. 285). **NST, Craig Barlow:** challenges cloud-only concentration treatment when firewalls/EMS/PACS already concentrate, warns against treating AWS use automatically as unacceptable, and asks guidance for nested SaaS-on-hyperscaler dependencies (p. 287). NST does not provide measured evidence that concentration is harmless. ^v7
- **UTC response, including CSA-labeled additions:** asks provider-isolation evidence, encryption/key management, accessible provider logs/forensics, downstream-provider consideration, explicit per-control shared responsibility, recurring reassessment and validated vendor-exit plans (pp. 121,260,285). The same response seeks contractual/certification satisfaction rather than liability for vendors' actual actions. Its strongest operational point is that the posted set lacks backup/recovery objectives; it asks treatment of provider-wide outage, third-party recovery-time/data-loss dependencies and exit continuity (pp. 338,366). Its reassessment notation is ambiguous about interval direction; do not convert it into an unambiguous 15-month ceiling. ^v8
- **Stated use cases are heterogeneous:** Hydro One considers security/IAM tools nearer-term and backup/disaster recovery later (p. 315); Tri-State prioritizes identity/security tooling, Entergy may evaluate SCADA-as-a-Service after regulatory clarity (p. 322), and NRG says its contemplated services would not control on-premises assets (p. 323). These are intentions, not deployments. ^v9

## Summary

Cloud permission has supporters who also want firmer security minima. The split is partly about architecture, but the survivability issue is deeper: what happens when the provider cannot supply access, evidence or service, or when its privileged mechanisms become malicious? The debate highlights a mismatch between utility accountability and provider authority. EEI/Duke seek adaptable assessment and bounded liability; Black Hills seeks aggregate oversight; UTC and several utilities seek auditable controls. None of those positions alone supplies an independent protection or recovery channel.

The actual July drafts already contain isolation and access-availability controls and a cloud-risk assessment list. The criticism concerns adequacy, measurable floors, evidence and missing parts of the future suite, rather than complete absence of all protections. Read [[CIP-105-1 informal draft - System protection July 2026]], [[CIP-113-1 informal draft - Supply chain July 2026]] and [[NERC cloud implementation plan - July 2026]] before claiming the entire intended framework omits recovery.

## Key numbers

- 50 response sets/about 135 people/about 89 companies/eight segments (p. 1). Do not infer sector support percentages from yes/no answers to 21 different questions.

## Methods and limits

Targeted reading of a 375-page report; trailing empty helper formfeed omitted from page count. Blank Response fields are not drafting-team decisions. No August-round consideration report was found in the project page or related-files material read October 15. No standalone APPA/NRECA/AWS/Microsoft/Google respondent was found; MGE refers to TAPS/Utility Services (p. 374), but that is not a TAPS submission. Provider product names and CSA labels do not establish independent filing provenance. The EEI spreadsheet/UTC attachment were named but not separately opened; the compiled narrative was read. Commenters state qualitative concerns/recommendations rather than calibrated probabilities or confidence intervals.
