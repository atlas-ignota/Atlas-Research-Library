---
type: topic
title: "Bulk-power cloud services and shared responsibility"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Bulk-power cloud services and shared responsibility

**Scope.** Bulk-power cloud-service responsibilities, proposed 100-series cyber standards, concentration and indirect-service dependencies, audit evidence and transition plans. [[Grid reliability mandates and implementation timing]] covers broader governance; [[Bulk-power equipment security and supply-chain mandates]] covers procurement duties. The approved virtualization rules and informal cloud drafts retain their separate legal status.

**Read this first.** This organizes the library’s source-note readings and preserves their edition, attribution and verification limits. Original publications and experiments were not independently rechecked in this organizer pass.

## Overview

- **NERC’s latest displayed cloud-project status is a concluded informal comment period, without approval of the posted suite.** [North American Electric Reliability Corporation undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20project%202023-09%20-%20Cloud%20services%20queue.md)
- **Draft CIP-105-1 would require controls to isolate or contain cyber-security zones, sensitive to operational needs.** [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-105-1%20informal%20draft%20-%20System%20protection%20July%202026.md)
- **Draft CIP-113-1 explicitly includes concentration and mutual dependency in procurement assessment.** [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-113-1%20informal%20draft%20-%20Supply%20chain%20July%202026.md)
- **FERC’s 2025 staff audits found two cloud-access-control uses without agreements demonstrating applicable responsibilities and compliance.** [Federal Energy Regulatory Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%202025%20CIP%20audits%20-%20Cloud%20control%20and%20evidence%20gaps.md)
- **The draft transition plan lists a future CIP-109-1; recovery’s absence from the first posted set does not establish permanent exclusion.** [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20implementation%20plan%20-%20July%202026.md)

## Facts

### Proposed service boundaries, duties and transition

- **North American Electric Reliability Corporation (2026).** R1 identifies high/medium/low BCSS and associated support categories before use; R2 requires review and senior approval "at least once every 15 calendar months" (p. 7). As of July 2026; original draft. Low-impact R1.3 names BCSS without matching R1.1.2/R1.2.2 associated-service enumeration. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-102-1%20informal%20draft%20-%20Identification%20July%202026.md)
- **North American Electric Reliability Corporation (2026).** R2 requires SSP review/approval and "Assignment of responsibility for control implementation and documentation." (R2.2, p. 7). R1/R2 reviews are at least every 15 calendar months. As of July 2026; original draft. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-103-1%20informal%20draft%20-%20Governance%20July%202026.md)
- **North American Electric Reliability Corporation (2026).** R2.4 requires controls "to isolate or contain Cyber Security Zones" while being sensitive to BES operational needs (TableR2, p. 10). As of July 2026; original draft. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-105-1%20informal%20draft%20-%20System%20protection%20July%202026.md)
- **North American Electric Reliability Corporation (2026).** Procurement assessment must include "Concentration Risk, Concentrated span of control (Mutual dependency)" (R1.1.1, p. 7). The list also covers end-of-life, subcontractors, sovereignty/residency, interfaces and service-interruption resiliency. As of July 2026; original draft. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-113-1%20informal%20draft%20-%20Supply%20chain%20July%202026.md)
- **North American Electric Reliability Corporation (2026).** The future-draft list includes "Reliability Standard CIP-109-1" alongside 104/106/108/110/111/112/115 (p. 1). As of July 2026; original plan. Recovery's absence from the first posted set does not establish its permanent exclusion from the intended suite. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20implementation%20plan%20-%20July%202026.md)
- **North American Electric Reliability Corporation (2024).** The scope expressly includes "Concentrated Span of control", "Reliance on indirect services" and "Blackstart scenarios" (pp. 3–4). As of revised 2024 edition; original scope language. These are risks to consider, not specified mitigation outcomes. [North American Electric Reliability Corporation 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20revised%20SAR%20-%20November%202024.md)
- **North American Electric Reliability Corporation (undated).** The latest displayed status says an "informal comment period" concluded August 21, 2026 (Status; accessed October 15). It covers CIP-002-9, CIP-102-1, CIP-103-1, CIP-105-1, CIP-113-1 and implementation. Original posting record, not approval. [North American Electric Reliability Corporation undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20project%202023-09%20-%20Cloud%20services%20queue.md)

- NERC’s July 2026 CIP-002-9 informal draft sends third-party cloud-provided or cloud-integrated services to CIP-102 identification; this separates proposed regimes rather than exempting hosted functions from all CIP. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-002-9%20informal%20draft%20-%20Cloud%20boundary%20July%202026.md)

### Audit evidence and approved virtualization controls

- **Federal Energy Regulatory Commission (2025).** Staff identified "two instances" of cloud EACMS/PACS use with missing agreements covering responsibilities, controls and compliance: SaaS PACS, and cloud MFA supporting EACMS/RDP access into ESP devices (printed p. 13/PDF 16). As of FY 2025; original anonymized audit findings. Both failed to demonstrate applicable CIP-004/CIP-010 compliance. [Federal Energy Regulatory Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%202025%20CIP%20audits%20-%20Cloud%20control%20and%20evidence%20gaps.md)
- **Federal Energy Regulatory Commission (2026).** FERC approves 11 revised CIP standards plus four new and 18 revised definitions (¶1). Original legal action March 19, 2026; final rule effective May 26, 2026 (Federal Register Dates). [Federal Energy Regulatory Commission 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%20Order%20919%20-%20Virtualization%20and%20exception%20oversight.md)

### Development forecasts and current status

- **North American Electric Reliability Corporation (2026).** The cloud review says priority was "elevated from medium to high" and estimated completion is "summer 2027" (enclosed minutes p.2, §2.b.ii). Original reported status; supersedes the RSDP's December 2026 forecast, but remains an early-2026 estimate. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PMOS%20March%202026%20package%20-%20Cloud%20priority%20and%20schedule.md)

## Views

### Drafting choices and stakeholder positions

- **GE Vernova Inc. (2025).** GE supports keeping latency/safety-critical functions local where required, while hosting suitable functions (p. 1). This conditional reservation is narrower than a blanket no-remote-control guarantee. [GE Vernova Inc. 2025 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/GE%20Vernova%20virtualization%20comments%20-%20Cloud%20recovery%20and%20assurance.md)
- **North American Electric Reliability Corporation (2026).** The team rejects the narrow bridge as primary solution because it could create gaps/duplication across governance, access, monitoring, incident response, recovery and supply chain in hybrid systems (pp. 8–11). [North American Electric Reliability Corporation 2026 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20architecture%20rationale%20-%20July%202026.md)
- **North American Electric Reliability Corporation (2026).** **EEI, Tricia Bynum:** supports the parallel 100-series with on-premises transition optional (p. 14). Accepts SSPs but warns there is no minimum adequacy floor, while a prescribed minimum may encourage bare compliance (p. 37). Dominion and many other utilities endorse EEI; Duke supports the overall architecture (pp. 11,13–15). [North American Electric Reliability Corporation 2026 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20draft%20comments%20-%20August%202026.md)
- **North American Electric Reliability Corporation (2024).** **Black Hills, Rachel Schuldt:** seeks a local component supplied by vendors, utility continuity plans assuming loss of cloud connection, and concentration governance above an individual utility, possibly at NERC. Its concern is simultaneous loss of tools across many utilities after provider or internet failure (pp. 18–20, especially 19). [North American Electric Reliability Corporation 2024 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20SAR%20comments%20-%20July%202024.md)
- **North American Electric Reliability Corporation (2024).** The team prefers high-level scope to EEI's detailed rewrite, agrees to consider equivalent security/reliability, removes the strong standalone-standard recommendation, most audit-approach wording, EACMS priority and fixed timing (p. 16). These are actual scope changes; future technical controls remain open. [North American Electric Reliability Corporation 2024 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20SAR%20consideration%20-%20December%202024.md)
- **North American Electric Reliability Corporation (2026).** **EEI, Andrea Koch:** supports optional parallel standards and system-level objectives but asks clear scope, shared responsibility, enterprise governance and audit evidence. Highlights limited bargaining power over large providers and avoiding excessive numbers of plans (pp. 14,38,52,74–75). [North American Electric Reliability Corporation 2026 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20white%20paper%20comments%20-%20February%202026.md)

- The December 2025 CIP/cloud drafting-team white paper proposes an objective-based 100-series with utility System Security Plans describing controls and third-party responsibilities, organized around system/service functions. The paper explicitly lacked NERC endorsement; its tentative CIP-116 proposal should remain separate from approved rules and later July 2026 posted drafts. [CIP cloud white paper v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP%20and%20Cloud%20Services%20-%20A%20New%20Way%20Forward.md)

## Contradictions

Order 919 is an approved virtualization rule. The July 2026 100-series texts and implementation plan are informal proposals. A summer 2027 development forecast is neither an approval nor an enforcement date.

## Key numbers

Counts, costs and clocks remain with their source-specific population and endpoint in Facts and Views.

## Open questions

No directly matching existing Q-note was found in the shared knowledge question filenames. Neighboring topic notes retain the related questions.

## Gaps

- Adopted cloud-suite text, binding transition dates and evidence of independently tested local continuity under unavailable or compromised shared services.
- Executed provider agreements, utility audit rights, recovery inputs and correlated-loss coverage; draft risk lists and stakeholder support do not verify these capabilities.

## Sources

- [2025 Lessons Learned from Commission-Led CIP Reliability Audits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%202025%20CIP%20audits%20-%20Cloud%20control%20and%20evidence%20gaps.md) · tier 1 · report · 2025
- [CIP-105-1 — Cyber Security — System Protection (Informal Draft 1)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-105-1%20informal%20draft%20-%20System%20protection%20July%202026.md) · tier 1 · standard · 2026
- [CIP-113-1 — Cyber Security — Supply Chain Risk Management (Informal Draft 1)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-113-1%20informal%20draft%20-%20Supply%20chain%20July%202026.md) · tier 1 · standard · 2026
- [Order No. 919; Virtualization Reliability Standards](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FERC%20Order%20919%20-%20Virtualization%20and%20exception%20oversight.md) · tier 1 · legislation · 2026
- [Project 2023-09: Comments Received on CIP & Cloud Services White Paper](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20white%20paper%20comments%20-%20February%202026.md) · tier 1 · report · 2026
- [Project 2023-09: Comments Received on CIP-002-9, CIP-102-1, CIP-103-1, CIP-105-1 and CIP-113-1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20draft%20comments%20-%20August%202026.md) · tier 1 · report · 2026
- [Project 2023-09: Comments Received on the Standard Authorization Request (May–July 2024)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20SAR%20comments%20-%20July%202024.md) · tier 1 · report · 2024
- [CIP & Cloud Services: A New Way Forward](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP%20and%20Cloud%20Services%20-%20A%20New%20Way%20Forward.md) · tier 2 · report · 2025
- [CIP-102-1 — Cyber Security — BES Cyber Services and Systems Identification (Informal Draft 1)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-102-1%20informal%20draft%20-%20Identification%20July%202026.md) · tier 2 · standard · 2026
- [GE Vernova Comments on Virtualization Reliability Standards NOPR, Docket RM24-8-000](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/GE%20Vernova%20virtualization%20comments%20-%20Cloud%20recovery%20and%20assurance.md) · tier 2 · report · 2025
- [Project 2023-09 Risk Management for Third-Party Cloud Services: Implementation Plan (July 2026 Draft)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20implementation%20plan%20-%20July%202026.md) · tier 2 · report · 2026
- [Project 2023-09 Risk Management for Third-Party Cloud Services: Revised Standard Authorization Request](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20revised%20SAR%20-%20November%202024.md) · tier 2 · report · 2024
- [Project 2023-09: Consideration of Comments on the Standard Authorization Request](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20SAR%20consideration%20-%20December%202024.md) · tier 2 · report · 2024
- [Project 2023-09: Consideration of Issues and Directives](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20cloud%20architecture%20rationale%20-%20July%202026.md) · tier 2 · report · 2026
- [Project Management and Oversight Subcommittee Agenda Package, March 17, 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PMOS%20March%202026%20package%20-%20Cloud%20priority%20and%20schedule.md) · tier 2 · report · 2026
- [CIP-002-9 — Cyber Security — BES Cyber System Categorization (Informal Draft 1)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-002-9%20informal%20draft%20-%20Cloud%20boundary%20July%202026.md) · tier 3 · standard · 2026
- [CIP-103-1 — Cyber Security — Security Management Controls (Informal Draft 1)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-103-1%20informal%20draft%20-%20Governance%20July%202026.md) · tier 3 · standard · 2026
- [Project 2023-09 Risk Management for Third-Party Cloud Services](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/NERC%20project%202023-09%20-%20Cloud%20services%20queue.md) · tier 3 · webpage · undated
