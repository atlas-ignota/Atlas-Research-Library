---
type: source
kind: report
title: "Internal Network Security Monitoring Feasibility Study: Feasibility of implementing INSM at locations containing low impact BES Cyber Systems and medium impact BES Cyber Systems without External Routable Connectivity"
author: ["North American Electric Reliability Corporation"]
issued: 2024-01-18
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/legal--regulatory/filings--orders/nerc-filings-to-ferc/2024/nerc-insm-feasibility-study-final-public.pdf"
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

# Internal Network Security Monitoring Feasibility Study: Feasibility of implementing INSM at locations containing low impact BES Cyber Systems and medium impact BES Cyber Systems without External Routable Connectivity

**Provenance.** Public, redacted January 2024 study and January 18 transmittal, filed under RM22-3-000 to satisfy Order 887. Found through the CIP-015 petition and read its methods, public results, risk analysis, challenges, alternatives and recommendations. Redacted CEII statistics were not available and were not reconstructed.

**Who is behind it.** NERC staff and the six Regional Entities conducted the study, drawing on mandatory entity responses, E-ISAC collaboration and earlier comments. NERC is both a security authority and a standards administrator negotiating implementation constraints. Its public report does not expose the data needed to independently audit many conclusions.

## Facts

- NERC issued the survey May 25, 2023 and responses closed July 25, after Board approval May 11; the study refers to "1,417 Reporting Entities" (pp. 2–3). The number opting out and most coverage counts are redacted. As of January 18, 2024; original collection record. ^f1
- Public Chapter 3 suppresses location, topology and challenge distributions using "[REDACTED]" (pp. 4–10). Thus the public report cannot supply the percentage of excluded assets or a nationwide implementation-cost total. As of January 18, 2024; original public-release limitation. ^f2
- The study states "Serial communications are not in scope" of the then-developing INSM requirements and that Order 887 was not intended to require adding ERC to facilitate monitoring (p. 18 and note 24). It explicitly warns that drafting was ongoing. As of January 18, 2024; original contemporaneous scope description, not a substitute for the later standard. ^f3

## Views

- NERC warns that coordinated compromise of multiple individually low-impact systems may equal or exceed the consequence of losing a medium/high-impact system. Asset-by-asset risk assessment can miss common vendor access and increasing IBR interconnection (pp. 12–14). This is a plausible scenario assessment, not a measured coordinated-attack loss. ^v1
- NERC recommends a roadmap: inventory, defensible architecture, remote-access MFA, budget/workforce preparation and staged INSM. It advises proceeding with high/medium-with-ERC deployments while tracking risk to adjust later expansion (pp. 20–23). It also cautions against requirements that reward retaining unsupported equipment (p. 23). ^v2

## Summary
The study is useful for understanding what the immediate carve-outs meant. NERC does not conclude that excluded systems are secure. It identifies correlated compromise, supply-chain access and distributed generation as reasons that low-impact status may understate aggregate risk. Yet it recommends foundational controls and a staged roadmap before wider INSM requirements.

The engineering barriers include old switches and network designs, inadequate inventories, retrofit outages, limited vendors, data analysis and response staff, and potential added connectivity. Costs include implementation, maintenance and support. NERC offers preventive design requirements for new assets and alternatives such as MFA and perimeter or host-based monitoring. These are recommendations, not an installed program or funded schedule.

The public survey cannot resolve how large those burdens are. It discloses collection dates and a reporting population but redacts most proportions, site counts and response findings. Its coordinated-risk discussion also directly challenges a survivability mandate that selects only individually high-impact assets without considering shared dependencies.

## Key numbers

- May 25–July 25, 2023 response window; 1,417 reporting entities, with an undisclosed opt-out count (pp. 2–3).
- Filed January 18, 2024 (transmittal); no unredacted national rollout budget or excluded-asset denominator available.

## Methods and limits
Mandatory Section 1600 data request, largely self-reported and mixed with expert assessment. Statistical results, underlying responses and sensitive asset detail are redacted; alternate-control effectiveness is argued rather than experimentally compared. A p. 15 sentence says medium systems without ERC in a passage about the first rollout, apparently inconsistent with the surrounding with-ERC sequence; this note follows the explicit final recommendations rather than that sentence.
