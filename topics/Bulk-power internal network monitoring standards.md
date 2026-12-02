---
type: topic
title: "Bulk-power internal network monitoring standards"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Bulk-power internal network monitoring standards

**Scope.** FERC and NERC internal-network security-monitoring scope, drafting and approval, implementation clocks, feasibility evidence and stakeholder positions. [[Grid reliability mandates and implementation timing]] covers the broader standards process; [[Bulk-power cloud services and shared responsibility]] covers hosted controls. [[Federal cyber directives and verified remediation]] covers emergency remediation rather than recurring utility monitoring.

**Read this first.** This organizes the library’s source-note readings and preserves their edition, attribution and verification limits. Original publications and experiments were not independently rechecked in this organizer pass.

## Overview

- **FERC’s 2022 proposal began with high- and medium-impact systems; the later connectivity distinction belongs to the final rule.** [Federal Energy Regulatory Commission 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Internal%20network%20monitoring%20proposal%20-%20FERC%202022.md)
- **Order 887’s fifteen-month standards-development clock and twelve-month excluded-system study clock start from different dates.** [Federal Energy Regulatory Commission 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Internal%20network%20monitoring%20direction%20-%20FERC%20Order%20887.md)
- **Order 907 approved CIP-015-1 with future implementation; rule effectiveness does not establish installed monitoring.** [Federal Energy Regulatory Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20approval%20and%20scope%20correction%20-%20FERC%20Order%20907.md)
- **Order 907-A excludes non-CIP assets sharing networks while retaining specified CIP-system paths.** [Federal Energy Regulatory Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015%20scope%20clarification%20-%20FERC%20Order%20907-A.md)
- **FERC approved the CIP-015-2 filing on August 10, 2026; approval and fleet rollout remain separate.** [Federal Energy Regulatory Commission 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20final%20approval%20-%20FERC%20August%202026.md)

## Facts

### Proposal, approval and implementation clocks

- **Federal Energy Regulatory Commission (2025).** FERC grants clarification that "non-CIP assets" remain outside the CIP-networked environment: non-CIP cyber assets, non-PACS controllers and non-EACMS firewalls are out of scope (Discussion, first subsection; ¶5 as reproduced in NERC 2026 petitionp.9). On shared networks, only the in-scope paths among BES Cyber Systems, EACMS, PACS and Protected Cyber Assets are covered, not all corporate traffic. As of August 21, 2025; original determination. [Federal Energy Regulatory Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015%20scope%20clarification%20-%20FERC%20Order%20907-A.md)
- **Federal Energy Regulatory Commission (2025).** FERC approved CIP-015-1, its implementation plan and effective date; the rule became effective "September 2, 2025" (Dates; ¶2). This was approval with a future rollout, not completed INSM deployment. As of June 26/July 2, 2025; original legal act. [Federal Energy Regulatory Commission 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20approval%20and%20scope%20correction%20-%20FERC%20Order%20907.md)
- **Federal Energy Regulatory Commission (2024).** FERC proposed to approve CIP-015-1 and simultaneously "extend INSM" to EACMS/PACS outside the ESP through a further revision (¶¶1, 21). Comments were due November 26, 2024; the revised filing would be due 12 months after final-rule effectiveness. As of September 19, 2024; original proposal. [Federal Energy Regulatory Commission 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20approval%20proposal%20and%20burden%20estimate%20-%20FERC%202024.md)
- **North American Electric Reliability Corporation (2024).** The first approach amended CIP-007; the initial January 8–17, 2024 ballot received "15.42 percent approval" (Exhibit F summary p. 3). The drafting team voted January 31 to create standalone CIP-015-1; the first standalone draft then received 48.52% approval in March (Exhibit F pp. 3–4). As of June 24, 2024; original development record. [North American Electric Reliability Corporation 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20petition%20and%20development%20record%20-%20NERC%202024.md)
- **Federal Energy Regulatory Commission (2026).** The operative action is "NERC's uncontested filing is hereby approved" and is "effective as of the date of this order" (p. 2). The filing requested approval of the implementation plan, violation factors/severity levels and retirement of CIP-015-1 alongside the new standard (p. 1). As of August 10, 2026; original approval. [Federal Energy Regulatory Commission 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20final%20approval%20-%20FERC%20August%202026.md)
- **Federal Energy Regulatory Commission (2026).** FERC estimates 360 affected entities, six responses each,14 hours per response,30,240 annual hours and "$4,097,822.40" total annual cost; average$11,382.84 per respondent (p. 64922 table). As of October 13, 2026; original estimate of additional paperwork. [Federal Energy Regulatory Commission 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20paperwork%20costs%20and%20approval%20confirmation%20-%20FERC%20October%202026.md)
- **North American Electric Reliability Corporation (2026).** The final February 24–March 5, 2026 ballot received "87.33% approval" for the standard and 86.93% for the plan; the Board adopted June 17 and NERC filed June 18 (petitionpp.2,7; ExhibitFpp.2–3). As of June 18, 2026; original development record. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20petition%20and%20implementation%20plan%20-%20NERC%202026.md)
- **Federal Energy Regulatory Commission (2023).** The binding development clock was "within 15 months" of the order's effective date; the excluded-system study was due within 12 months of issuance (¶¶6–7, 86–91; Dates). These are different starting dates. As of January 19, 2023; original direction. [Federal Energy Regulatory Commission 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Internal%20network%20monitoring%20direction%20-%20FERC%20Order%20887.md)
- **Federal Energy Regulatory Commission (2022).** The proposal covered high- and medium-impact BES Cyber Systems without the later medium-impact connectivity restriction: "high and medium impact" (Summary; ¶¶1–4). Comments were due March 28, 2022 (Dates). As of January 20, 2022; original proposal. [Federal Energy Regulatory Commission 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Internal%20network%20monitoring%20proposal%20-%20FERC%202022.md)

### Coverage, feasibility and recovery boundaries

- **North American Electric Reliability Corporation (2026).** The drafting team expressly says ACES's backup/recovery suggestion would be "out of scope for this project" (p.152). It bases scope on Orders 907 and 907-A. Original February 2026 process response, not a FERC finding against recovery controls. [North American Electric Reliability Corporation 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/INSM%20comments%202026%20-%20Recovery%20proposal%20ruled%20outside%20project%20scope.md)
- **North American Electric Reliability Corporation (2024).** NERC issued the survey May 25, 2023 and responses closed July 25, after Board approval May 11; the study refers to "1,417 Reporting Entities" (pp. 2–3). The number opting out and most coverage counts are redacted. As of January 18, 2024; original collection record. [North American Electric Reliability Corporation 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/INSM%20feasibility%20study%20for%20excluded%20systems%20-%20NERC%202024.md)

## Views

### Stakeholder positions on scope and delivery

- **Cynalytica (2022).** Cynalytica says passive serial-monitoring technology already exists and rejects treating those systems as unmonitorable legacy assets (p. 2). It acknowledges staffing/technology costs, favors timely rate-recovery incentives and consideration of managed-security providers, and identifies reconnaissance/pivot value even at low-impact sites (pp. 3–4). No itemized cost or independent field validation accompanies these positions. [Cynalytica 2022 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cynalytica%20INSM%20comments%20-%20Serial%20systems%20and%20low%20impacts%202022.md)
- **Microsoft Corporation (2022).** Microsoft identifies managed-switch replacement, OEM approval, switch mirroring/taps, network loading, aggregation and trained responders as practical prerequisites (pp. 7–10). It favors cloud connectivity and cloud SIEM to reduce maintenance resources (pp. 2,5–6,9), a recommendation aligned with its commercial interests. [Microsoft Corporation 2022 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Microsoft%20INSM%20comments%20-%20Scope%20and%20implementation%20timing%202022.md)
- **Nozomi Networks (2022).** Nozomi supports low-impact expansion, minimum OT-protocol coverage, active/passive-mode clarity and training. It argues per-asset pricing and cloud/on-premise options make broad deployment manageable (pp. 1–3). It gives no dollar estimate, measured error rate or empirical demonstration of lower whole-program cost. [Nozomi Networks 2022 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Nozomi%20INSM%20comments%20-%20Anomaly%20detection%20and%20pricing%202022.md)
- **OpenPolicy (2024).** It recommends agentless and modular architecture, AI/ML-assisted anomaly detection and remediation, scenario-based workforce training and encrypted logs (pp. 2–4). These are proposed design choices and product-aligned claims, not verified capabilities of the mandated system. [OpenPolicy 2024 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OpenPolicy%20supports%20wider%20CIP-015%20monitoring%20-%202024.md)
- **Operational Technology Cybersecurity Coalition (2022).** The coalition favors eventually covering every impact class, vendor-neutral interoperable standards and automation that could make deployment affordable and improve intelligence sharing (pp. 2–5). It argues lateral paths and IT/OT convergence make nominally low-impact exclusions risky; cited historical cases and NERC 2019 statistics are repeated evidence, not freshly generated data. No dollar estimate is supplied. [Operational Technology Cybersecurity Coalition 2022 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OT%20Cybersecurity%20Coalition%20INSM%20comments%20-%202022.md)

- TAPS’s March 2022 INSM comment reports an unnamed member’s $250,000–$500,000 estimate for 30 days of limited traffic capture. It is an advocacy cost anecdote, without representative actual expenditure. [Transmission Access Policy Study Group 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TAPS%20comments%20on%20low-impact%20INSM%20scope%20-%202022.md)

- The utility associations’ March 2022 comment seeks high-impact and medium-impact control-center coverage initially, rather than all medium systems or lows. Order 887 only partly accepted that scope request. [Edison Electric Institute 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Utility%20trade%20associations%20INSM%20scope%20and%20storage%20costs%20-%202022.md)

- The utility associations’ November 2024 comment supports CIP-015-1 approval while opposing expansion to EACMS/PACS outside electronic perimeters. This is the coalition’s requested scope, separate from FERC’s final decision. [American Public Power Association 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Utility%20trade%20associations%20oppose%20external%20INSM%20expansion%20-%202024.md)

## Contradictions

The 2022 proposal, Order 887, CIP-015-1 and CIP-015-2 describe successive scope decisions. Their differences are version history. Vendor-supported wider coverage and utility implementation objections remain attributed positions.

## Key numbers

Counts, costs and clocks remain with their source-specific population and endpoint in Facts and Views.

## Open questions

No directly matching existing Q-note was found in the shared knowledge question filenames. Neighboring topic notes retain the related questions.

## Gaps

- Public asset-level deployment, retained-data coverage, analyst capacity and verified detection/response outcomes.
- The public feasibility study redacts coverage and cost distributions; vendor advocacy supplies neither a national cost census nor an effect estimate.

## Sources

- [Critical Infrastructure Protection Reliability Standard CIP-015-1—Cyber Security—Internal Network Security Monitoring - Order No. 907](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20approval%20and%20scope%20correction%20-%20FERC%20Order%20907.md) · tier 1 · legislation · 2025
- [Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems - Order No. 887](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Internal%20network%20monitoring%20direction%20-%20FERC%20Order%20887.md) · tier 1 · legislation · 2023
- [Petition of the North American Electric Reliability Corporation for Approval of Proposed Reliability Standard CIP-015-1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20petition%20and%20development%20record%20-%20NERC%202024.md) · tier 1 · report · 2024
- [Petition of the North American Electric Reliability Corporation for Approval of Proposed Reliability Standard CIP-015-2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20petition%20and%20implementation%20plan%20-%20NERC%202026.md) · tier 1 · report · 2026
- [Comments of Microsoft Corporation on Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Microsoft%20INSM%20comments%20-%20Scope%20and%20implementation%20timing%202022.md) · tier 2 · report · 2022
- [Comments of the American Public Power Association, Edison Electric Institute, Electric Power Supply Association, Large Public Power Council, and National Rural Electric Cooperative Association on CIP-015-1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Utility%20trade%20associations%20oppose%20external%20INSM%20expansion%20-%202024.md) · tier 2 · report · 2024
- [Comments of the Edison Electric Institute, the American Public Power Association, the Large Public Power Council, the National Rural Electric Cooperative Association, and the Electric Power Supply Association on Internal Network Security Monitoring](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Utility%20trade%20associations%20INSM%20scope%20and%20storage%20costs%20-%202022.md) · tier 2 · report · 2022
- [Comments of the Transmission Access Policy Study Group on Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TAPS%20comments%20on%20low-impact%20INSM%20scope%20-%202022.md) · tier 2 · report · 2022
- [Commission Information Collection Activities (FERC-725B); Comment Request; Extension - Update to CIP-015-2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20paperwork%20costs%20and%20approval%20confirmation%20-%20FERC%20October%202026.md) · tier 2 · legislation · 2026
- [Consideration of Comments: Project 2025-02 Internal Network Security Monitoring Standard Revision](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/INSM%20comments%202026%20-%20Recovery%20proposal%20ruled%20outside%20project%20scope.md) · tier 2 · report · 2026
- [Critical Infrastructure Protection Reliability Standard CIP-015-1 – Cyber Security – Internal Network Security Monitoring - Order No. 907-A, Order on Clarification](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015%20scope%20clarification%20-%20FERC%20Order%20907-A.md) · tier 2 · legislation · 2025
- [Critical Infrastructure Protection Reliability Standard CIP-015-1—Cyber Security—Internal Network Security Monitoring (2024 proposed rule)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-1%20approval%20proposal%20and%20burden%20estimate%20-%20FERC%202024.md) · tier 2 · legislation · 2024
- [Internal Network Security Monitoring Feasibility Study: Feasibility of implementing INSM at locations containing low impact BES Cyber Systems and medium impact BES Cyber Systems without External Routable Connectivity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/INSM%20feasibility%20study%20for%20excluded%20systems%20-%20NERC%202024.md) · tier 2 · report · 2024
- [Letter Order Approving Reliability Standard CIP-015-2 and Associated Implementation Plan, Violation Risk Factors and Violation Severity Levels](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CIP-015-2%20final%20approval%20-%20FERC%20August%202026.md) · tier 2 · legislation · 2026
- [Comments of the Operational Technology Cybersecurity Coalition on Internal Network Security Monitoring](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OT%20Cybersecurity%20Coalition%20INSM%20comments%20-%202022.md) · tier 3 · report · 2022
- [Cynalytica Comments on Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Cynalytica%20INSM%20comments%20-%20Serial%20systems%20and%20low%20impacts%202022.md) · tier 3 · report · 2022
- [Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems (2022 proposed rule)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Internal%20network%20monitoring%20proposal%20-%20FERC%202022.md) · tier 3 · legislation · 2022
- [Nozomi Networks Comments on Internal Network Security Monitoring for High and Medium Impact Bulk Electric System Cyber Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Nozomi%20INSM%20comments%20-%20Anomaly%20detection%20and%20pricing%202022.md) · tier 3 · report · 2022
- [OpenPolicy Comments on Critical Infrastructure Protection Reliability Standard CIP-015-1—Cyber Security—Internal Network Security Monitoring](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OpenPolicy%20supports%20wider%20CIP-015%20monitoring%20-%202024.md) · tier 3 · report · 2024

