---
type: topic
title: "Third-party service exits and continuity of customer state"
areas: ["AI security and control"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Third-party service exits and continuity of customer state

**Scope.** Financial-sector records on third-party exit plans, state access, migration, intermediary failure, reconciliation and consumer recovery. These are operational and regulatory precedents for AI-service continuity; they do not establish that every financial duty applies to AI providers or that a substitute model preserves a workflow. [[Shared infrastructure suppliers and fallback capacity]] covers concentration and substitutability; [[Model and API withdrawal, migration and service continuity]] covers model-specific changes; [[Evidence preservation agreements for AI incident review]] covers retained investigation evidence.

## Overview

- **FCA found that TSB had lost a usable rollback option before its migration problems unfolded.** Contractual exit and disabling of the old platform made rollback essentially impossible. [Financial Conduct Authority 2022 f2](../sources/AI%20security%20and%20control/2026-10-16/Final%20Notice%20-%20TSB%20Bank%20plc%20-%20FCA%202022.md)
- **Exit testing can be analytical rather than an executed switch.** EBA’s 2019 guidance permits transfer-cost, impact, resource and timing analysis; the legal and guidance records must retain their different status. [European Banking Authority 2019 f2](../sources/AI%20security%20and%20control/2026-10-16/EBA%20outsourcing%20guidelines%202019%20-%20Exit%20plans%20and%20supervisory%20review.md)
- **CFPB alleges that lost intermediary records and dashboard access preceded customer freezes.** Its Synapse pleading describes May 11, 2024 interruptions; Hill later reported over 100,000 customers losing account access, without a deduplicated counting method. [Consumer Financial Protection Bureau 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20v%20Synapse%20-%20Complaint%20on%20missing%20records%20and%20frozen%20funds.md) [Hill 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/Travis%20Hill%20-%20Synapse%20recordkeeping%20and%20limits%20of%20deposit%20insurance.md)
- **Reconciliation and service restoration need not reach the same endpoint.** The Synapse trustee reports winding down estate reconciliation in April 2025 because of cost, complexity and inadequate funds. [McWilliams 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20sixteenth%20status%20report%20April%202025.md)
- **Compensation allocation is distinct from payment.** CFPB records Synapse fund allocations in November 2025 and May 2026; those entries do not establish executed distributions. [Consumer Financial Protection Bureau undated f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20Civil%20Penalty%20Fund%20-%20Synapse%20allocations%20through%20May%202026.md)

## Facts

### Exit feasibility and surviving replacement options

- FCA's December 2022 TSB notice finds rollback after the April 2018 migration essentially impossible: contractual exit surrendered the old-platform alternative, which faced disabling. Prior migration preparation did not preserve a usable rollback route. [Financial Conduct Authority 2022 f2](../sources/AI%20security%20and%20control/2026-10-16/Final%20Notice%20-%20TSB%20Bank%20plc%20-%20FCA%202022.md)

- Blue Ridge's 2024 Form 10-K reports exiting BaaS deposits during 2024 and no active fintech-channel end users at year-end. This issuer completion claim does not itself establish uninterrupted customer access. [Blue Ridge Bankshares 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/Blue%20Ridge%20Bankshares%202024%2010-K%20-%20Completed%20BaaS%20deposit%20exit.md)

- DORA Article 28 requires comprehensive, documented and periodically tested exit plans for ICT supporting critical or important functions, including alternatives and secure transfer or reintegration. These are legal duties; the source does not demonstrate a particular entity's successful exit. [DORA - Provider exit substitutability and supervisory withdrawal f2](../sources/AI%20security%20and%20control/2026-10-16/DORA%20-%20Provider%20exit%20substitutability%20and%20supervisory%20withdrawal.md).

### Reconstruction, reconciliation and usable recovery

- Synapse's June 2024 trustee report relays banks' approximately $180 million cash against $265 million trial balances, suggesting an apparent $85 million shortfall. These are bank estimates rather than established theft or final consumer loss. [McWilliams 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20amended%20initial%20status%20report%20June%202024.md)

- Synapse's November 2024 trustee report shows bank-reported distributions at different dates: AMG $104.0 million by July 16, Lineage $49.2 million by August 29, and Evolve zero through October 22. These are not uniform user outage durations. [McWilliams 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20twelfth%20status%20report%20November%202024.md)

- The Synapse trustee's April 10, 2025 report says estate reconciliation was wound down because of cost, complexity and inadequate funds. This is the trustee's account of an ended reconstruction effort rather than completed reconciliation. [McWilliams 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20sixteenth%20status%20report%20April%202025.md)

- Yotta's November 19, 2024 update relays user reports that some ACH payments were starting to arrive. These reports document an early receipt milestone, without verifying all balances or a final consumer-loss census. [Yotta undated f1](../sources/AI%20security%20and%20control/2026-10-16/Yotta%20-%20Payment%20processing%20updates%20and%20reported%20recovery.md)

### Records and authority surviving intermediary failure

- The Federal Reserve and Arkansas supervisors' June 11, 2024 Evolve order requires a 90-day plan assigning bank/fintech ledger responsibilities through material business disruption. This is a records-responsibility duty rather than proof of working recovery. [Board of Governors of the Federal Reserve System 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/Evolve%20Bank%20-%20Federal%20Reserve%20cease%20and%20desist%20order%20June%202024.md)

- FDIC's October 2024 proposed custodial-account rule warns unreliable third-party records could obstruct prompt insurance determinations. The Synapse-grounded assessment is a proposal and risk rationale, without a measured insurance payout delay in that case. [Federal Deposit Insurance Corporation 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/FDIC%20-%20Proposed%20custodial%20account%20recordkeeping%20rule%20October%202024.md)

### Service loss and affected-customer denominators

- FDIC Vice Chairman Travis Hill stated September 17, 2024 that over 100,000 Synapse customers lost account access. The official retrospective supplies a qualified scale without a deduplicated counting method. [Hill 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/Travis%20Hill%20-%20Synapse%20recordkeeping%20and%20limits%20of%20deposit%20insurance.md)

- CFPB alleges Synapse stopped Evolve dashboard access and daily ledger reports on May 11, 2024, followed by Evolve and Lineage freezes. This regulator pleading supplies allegations of the interruption mechanism rather than adjudicated operational measurements. [Consumer Financial Protection Bureau 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20v%20Synapse%20-%20Complaint%20on%20missing%20records%20and%20frozen%20funds.md)

### Legal withdrawal, compensation allocation and actual receipt

- The September 12, 2025 Synapse judgment permanently enjoins listed custodial and payment activities while separately allowing asset recovery. This legal remedy follows operational cessation and does not establish completed consumer redress. [U.S. Bankruptcy Court 2025 f2](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20v%20Synapse%20-%20Stipulated%20judgment%20and%20recovery%20measure.md)

- CFPB's fund page records Synapse allocations of $46,248,291 in November 2025 and $8,965,767 in May 2026. Allocation sets money aside; these entries do not show executed payments or completed recovery. [Consumer Financial Protection Bureau undated f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20Civil%20Penalty%20Fund%20-%20Synapse%20allocations%20through%20May%202026.md)

- CFPB's payment directory listed Synapse in neither ongoing nor closed cases when inspected October 16, 2026. This directory observation bounds public distribution evidence; it does not prove no consumer received any recovery. [Consumer Financial Protection Bureau undated f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20payments%20directory%20-%20No%20Synapse%20distribution%20listed%20October%202026.md)

### Legal status, scope and transition dates

- EU Delegated Regulation 2024/1773 requires documented exit plans and periodic review/testing for relevant critical-function ICT arrangements; the legal requirement does not itself establish a demonstrated provider migration. [European Commission 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/DORA%202024-1773%20-%20Realistic%20and%20periodically%20tested%20exit%20plans.md)

- EBA's September 2026 replacement guidelines concern non-ICT services alongside DORA and retain placeholder application/repeal dates; they should not be treated as already applicable AI-provider exit rules. [European Banking Authority 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/EBA%20third-party%20guidelines%202026%20-%20Non-ICT%20scope%20and%20pending%20application.md)

- The June 2023 US interagency third-party guidance says it has no force of law and imposes no new requirements; its considerations should not be presented as a universal binding migration-test mandate. [Board of Governors of the Federal Reserve System 2023 f1](../sources/AI%20security%20and%20control/2026-10-16/US%20banking%20agencies%202023%20-%20Third-party%20termination%20and%20continuity%20guidance.md)

- OCC's September 2026 announcement proposes risk-tailored third-party guidance; it does not establish final adoption, repeal of the 2023 guidance or operative new exit-testing duties. [Office of the Comptroller of the Currency 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/OCC%20September%202026%20-%20Proposed%20third-party%20guidance%20remains%20a%20proposal.md)

- The April 2026 US model-risk guidance excludes generative and agentic AI while expecting ordinary risk governance for excluded tools; that scope boundary establishes no generative-model exit-test requirement. [Board of Governors of the Federal Reserve System 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/US%20model%20risk%20guidance%202026%20-%20Generative%20and%20agentic%20AI%20excluded%20from%20scope.md)

- The Bank of England's March 18, 2026 central-counterparty outsourcing statement takes effect March 18, 2027; the earlier statement applies meanwhile. Its exit-planning provisions are prospective supervisory requirements rather than completed migrations. [Bank of England 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/Updated%20outsourcing%20and%20third-party%20risk%20management%20-%20Central%20counterparties%202026.md)

- ECB's July 2025 cloud-outsourcing guide explicitly establishes no legally binding requirements, practices or rules. It presents supervisory good practices, so its exit-testing template should not be described as a binding migration obligation. [European Central Bank. 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/ECB%20cloud%20outsourcing%20guide%202025%20-%20Exit%20feasibility%20and%20migration-step%20testing.md)

- SBI VC Trade announced a definitive DMM Bitcoin asset-transfer agreement with customer migration planned for March 2025; this prospective announcement alone establishes neither completed transfer nor remediation of the original custody-security weaknesses. [SBI VC Trade Co. 2024 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/SBI%20VC%20Trade%20-%20DMM%20Account%20and%20Asset%20Transfer%20Agreement%202024.md).

### Test design, disruption tolerances and reviewed plan gaps

- EBA's 2019 outsourcing guidelines allow analytical transfer-cost, impact, resource and timing work as exit-plan testing; 'sufficiently tested' does not necessarily mean an actual migration occurred. [European Banking Authority 2019 f2](../sources/AI%20security%20and%20control/2026-10-16/EBA%20outsourcing%20guidelines%202019%20-%20Exit%20plans%20and%20supervisory%20review.md)

- PRA's current November 2024 SS2/21 edition expects maintained, tested continuity plans and documented exit strategies for material outsourcing, distinguishing stressed supplier failure from planned commercial exits. [Prudential Regulation Authority 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/PRA%20SS2-21%20-%20Stressed%20provider%20exits%20and%20risk-based%20testing.md)

- ECB's 2024 observations report 21% with contingency/exit-plan design or implementation weaknesses; the underlying questionnaire evidence is distinct from an observed provider-migration failure rate. [European Central Bank 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/ECB%20IT%20risk%20observations%202024%20-%20Exit-plan%20weaknesses%20found%20in%20supervision.md)

- PRA SS1/21 requires impact tolerances to include time metrics for maximum tolerable disruption under peak conditions; a service-level harm limit differs from an individual provider's restoration target. [Prudential Regulation Authority 2022 f1](../sources/AI%20security%20and%20control/2026-10-16/PRA%20SS1-21%20-%20Impact%20tolerances%20and%20third-party%20failure%20scenarios.md)

- FCA's 2013 review found firms' exit plans had not considered stressed conditions: switching was too complex for rapid recovery and interim client-service continuity was inadequately addressed. [Financial Conduct Authority 2013 f2](../sources/AI%20security%20and%20control/2026-10-16/FCA%20asset-management%20outsourcing%20review%202013%20-%20Seventeen%20firms%20and%20unworkable%20exits.md)

- PRA's December 2019 consultation reports insurer contingency-plan review practices including assessing provider substitutability, alternatives, implementation time and resources. These are observed planning practices rather than a witnessed successful supplier replacement. [Prudential Regulation Authority 2019 f2](../sources/AI%20security%20and%20control/2026-10-16/Outsourcing%20and%20third%20party%20risk%20management%20-%20PRA%20CP30-19.md)

- FCA's March 2020 desk review found most, but not all, life insurers had exit plans, with omissions around infrastructure/data movement, insolvency, staffing or alternatives. This is completed plan-review evidence, without a live exercised exit. [Financial Conduct Authority 2020 f2](../sources/AI%20security%20and%20control/2026-10-16/FCA%20life-insurance%20outsourcing%20review%202020%20-%20Exit%20plans%20reviewed%20and%20gaps%20found.md)

- The FCA’s March 2026 supervisory review says some firms tested disruptions jointly with third parties; this qualitative observation does not publish an end-to-end service-exit exercise. [Financial Conduct Authority 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/FCA%20operational%20resilience%202026%20-%20Self-assessment%20review%20and%20testing%20evidence%20gaps.md)

### Supervisory control and disclosure boundaries

- The ESAs' July 2026 statement reports targeted engagement with relevant critical ICT providers to inform risk assessment and 2027 oversight; it names no customer exit or model substitution test. [European Banking Authority 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/ESAs%20July%202026%20frontier%20AI%20statement%20-%20DORA%20oversight%20engagement%20and%20cyber%20risk.md)

- FCA's April 2026 supervisory page describes an unnamed bank relying on questionnaires and independent attestations without validating material third-party security assertions. The internal-audit finding is not attributed to the October 2025 AWS outage. [Financial Conduct Authority 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/FCA%20wholesale-bank%20supervision%20on%20October%202025%20AWS%20disruption.md)

- FDIC's January 30, 2024 Lineage order required a general orderly-termination contingency plan within 60 days. That is a plan-submission deadline rather than a deadline for completing an operational exit. [Federal Deposit Insurance Corporation 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/Lineage%20Bank%20-%20FDIC%20consent%20order%20January%202024.md)

- FDIC's May 21, 2024 Thread Bank order requires exit plans covering third- through fifth-party providers, response steps, staffing, customer notices, outside assistance and notifications. It specifies planning contents without documenting a completed migration. [Federal Deposit Insurance Corporation 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/Thread%20Bank%20-%20FDIC%20consent%20order%20May%202024.md)

- FDIC terminated Thread Bank's May 2024 consent order on December 22, 2025. The legal termination alone does not verify a completed provider migration or uninterrupted customer service. [Federal Deposit Insurance Corporation 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/Thread%20Bank%20-%20FDIC%20termination%20of%20consent%20order%20December%202025.md)

- The ESAs' July 2025 DORA oversight guide says recommendations and follow-up opinions are nonpublic. Public silence therefore cannot establish the absence of supervisory recommendations or completed provider-withdrawal cases. [European Banking Authority 2025 f1](../sources/AI%20security%20and%20control/2026-10-16/DORA%20oversight%20guide%20-%20Nonpublic%20recommendations%20and%20remedial%20timelines.md)

- UK regulators' SS6/24 requires critical providers to support effective, orderly and timely termination, recovering or returning firm assets and transferring where applicable. This transition duty specifies expected behavior rather than demonstrating a completed migration. [Bank of England 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/UK%20critical%20third%20parties%20SS6-24%20-%20Termination%20support%20and%20exercise%20requirements.md)

### AI concentration and supplier-switch proposals

- ECB supervisor Pedro Machado's February 2026 keynote explicitly connects generative-AI concentration, lock-in, resilience and exit risks to DORA; it publishes no measured model-provider switch. [Machado 2026 f1](../sources/AI%20security%20and%20control/2026-10-16/ECB%20Machado%202026%20-%20Generative%20AI%20dependencies%20linked%20to%20DORA%20and%20exit%20risk.md)

- The Bank of England's September 2026 forum synthesis describes modular layers to reduce single-model or vendor dependence; it supplies no named operational fallback exercise or measured substitution outcome. [Bank of England 2026 f2](../sources/AI%20security%20and%20control/2026-10-16/Bank%20of%20England%20harness%20engineering%202026%20-%20Model%20flexibility%20without%20a%20new%20rule.md)

## Views

The source positions and requirements are attributed in Facts; no additional comparative assessment is introduced here.

## Contradictions

- Binding rules, nonbinding guidance, consultations, plan-submission deadlines, consent-order termination and completed exits are distinct legal or operational events. A documentation deadline is not a tolerable service-outage interval.
- The apparent June 2024 Synapse shortfall was a bank-estimated reconciliation difference, not an established theft or final loss amount. Subsequent bank distributions, estate reconciliation, compensation allocations and individual receipts use different populations and endpoints. [McWilliams 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20amended%20initial%20status%20report%20June%202024.md) [McWilliams 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20twelfth%20status%20report%20November%202024.md) [Consumer Financial Protection Bureau undated f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20Civil%20Penalty%20Fund%20-%20Synapse%20allocations%20through%20May%202026.md)

## Key numbers

- Lineage’s January 2024 order specifies 60 days to submit a contingency plan, not to finish an exit. [Federal Deposit Insurance Corporation 2024 f2](../sources/AI%20security%20and%20control/2026-10-16/Lineage%20Bank%20-%20FDIC%20consent%20order%20January%202024.md)
- Hill’s September 2024 statement describes over 100,000 customers losing access; it supplies no deduplicated counting method. [Hill 2024 f1](../sources/AI%20security%20and%20control/2026-10-16/Travis%20Hill%20-%20Synapse%20recordkeeping%20and%20limits%20of%20deposit%20insurance.md)
- CFPB records Synapse allocations of $46,248,291 in November 2025 and $8,965,767 in May 2026. [Consumer Financial Protection Bureau undated f1](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20Civil%20Penalty%20Fund%20-%20Synapse%20allocations%20through%20May%202026.md)

## Open questions

The model-specific question is retained in [[Model and API withdrawal, migration and service continuity]]: what state, capacity and user functions does an actual replacement preserve?

## Gaps

- A named end-to-end provider exit measured from activation decision through state reconciliation, useful output, backlog clearance and customer receipt, with comparison to the plan.
- Public implementation evidence behind nonpublic supervisory recommendations, and verification of whether planning and testing duties caused better continuity.
- AI-service analogues identifying the state, credentials, proprietary components, staffing, funded successor and acceptance criteria needed for a useful switch.
- Completed distribution evidence following the recorded Synapse allocations; the October 2026 directory observation alone establishes neither payment nor nonpayment to every customer.

## Sources

- [Amended Chapter 11 Trustee’s Initial Status Report — In re Synapse Financial Technologies, Inc.](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20amended%20initial%20status%20report%20June%202024.md) · tier 1 · report · 2024
- [Chapter 11 Trustee’s Sixteenth Status Report — In re Synapse Financial Technologies, Inc.](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20sixteenth%20status%20report%20April%202025.md) · tier 1 · report · 2025
- [Chapter 11 Trustee’s Twelfth Status Report — In re Synapse Financial Technologies, Inc.](../sources/AI%20security%20and%20control/2026-10-16/Synapse%20-%20Trustee%20twelfth%20status%20report%20November%202024.md) · tier 1 · report · 2024
- [Commission Delegated Regulation (EU) 2024/1773 of 13 March 2024 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying the detailed content of the policy regarding contractual arrangements on the use of ICT services supporting critical or important functions provided by ICT third-party service providers](../sources/AI%20security%20and%20control/2026-10-16/DORA%202024-1773%20-%20Realistic%20and%20periodically%20tested%20exit%20plans.md) · tier 1 · legislation · 2024
- [Consumer Financial Protection Bureau v. Synapse Financial Technologies, Inc. — Complaint](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20v%20Synapse%20-%20Complaint%20on%20missing%20records%20and%20frozen%20funds.md) · tier 1 · report · 2025
- [Consumer Financial Protection Bureau v. Synapse Financial Technologies, Inc. — Stipulated Final Judgment and Order](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20v%20Synapse%20-%20Stipulated%20judgment%20and%20recovery%20measure.md) · tier 1 · standard · 2025
- [ECB guide on outsourcing cloud services to cloud service providers.](../sources/AI%20security%20and%20control/2026-10-16/ECB%20cloud%20outsourcing%20guide%202025%20-%20Exit%20feasibility%20and%20migration-step%20testing.md) · tier 1 · report · 2025
- [Final Report on EBA Guidelines on outsourcing arrangements](../sources/AI%20security%20and%20control/2026-10-16/EBA%20outsourcing%20guidelines%202019%20-%20Exit%20plans%20and%20supervisory%20review.md) · tier 1 · report · 2019
- [In the Matter of Evolve Bancorp, Inc. and Evolve Bank & Trust — Cease and Desist Order](../sources/AI%20security%20and%20control/2026-10-16/Evolve%20Bank%20-%20Federal%20Reserve%20cease%20and%20desist%20order%20June%202024.md) · tier 1 · standard · 2024
- [In the Matter of Lineage Bank, Franklin, Tennessee — Consent Order FDIC-23-0041b](../sources/AI%20security%20and%20control/2026-10-16/Lineage%20Bank%20-%20FDIC%20consent%20order%20January%202024.md) · tier 1 · standard · 2024
- [In the Matter of Thread Bank, Rogersville, Tennessee — Consent Order FDIC-24-0022b](../sources/AI%20security%20and%20control/2026-10-16/Thread%20Bank%20-%20FDIC%20consent%20order%20May%202024.md) · tier 1 · standard · 2024
- [Interagency Guidance on Third-Party Relationships: Risk Management](../sources/AI%20security%20and%20control/2026-10-16/US%20banking%20agencies%202023%20-%20Third-party%20termination%20and%20continuity%20guidance.md) · tier 1 · report · 2023
- [Outsourcing in the life insurance sector](../sources/AI%20security%20and%20control/2026-10-16/FCA%20life-insurance%20outsourcing%20review%202020%20-%20Exit%20plans%20reviewed%20and%20gaps%20found.md) · tier 1 · report · 2020
- [Recordkeeping for Custodial Accounts](../sources/AI%20security%20and%20control/2026-10-16/FDIC%20-%20Proposed%20custodial%20account%20recordkeeping%20rule%20October%202024.md) · tier 1 · standard · 2024
- [Regulation (EU) 2022/2554 of the European Parliament and of the Council of 14 December 2022 on digital operational resilience for the financial sector and amending Regulations (EC) No 1060/2009, (EU) No 648/2012, (EU) No 600/2014, (EU) No 909/2014 and (EU) 2016/1011](../sources/AI%20security%20and%20control/2026-10-16/DORA%20-%20Provider%20exit%20substitutability%20and%20supervisory%20withdrawal.md) · tier 1 · legislation · 2022
- [SS1/21: Operational resilience: Impact tolerances for important business services](../sources/AI%20security%20and%20control/2026-10-16/PRA%20SS1-21%20-%20Impact%20tolerances%20and%20third-party%20failure%20scenarios.md) · tier 1 · report · 2022
- [SS2/21: Outsourcing and third party risk management](../sources/AI%20security%20and%20control/2026-10-16/PRA%20SS2-21%20-%20Stressed%20provider%20exits%20and%20risk-based%20testing.md) · tier 1 · report · 2024
- [SS6/24: Operational resilience: Critical third parties to the UK financial sector](../sources/AI%20security%20and%20control/2026-10-16/UK%20critical%20third%20parties%20SS6-24%20-%20Termination%20support%20and%20exercise%20requirements.md) · tier 1 · report · 2024
- [Blue Ridge Bankshares, Inc. — Form 10-K for the year ended December 31, 2024](../sources/AI%20security%20and%20control/2026-10-16/Blue%20Ridge%20Bankshares%202024%2010-K%20-%20Completed%20BaaS%20deposit%20exit.md) · tier 2 · report · 2025
- [Civil Penalty Fund](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20Civil%20Penalty%20Fund%20-%20Synapse%20allocations%20through%20May%202026.md) · tier 2 · webpage · undated
- [Digital Operational Resilience Act (DORA): Oversight of critical third-party providers — Guide on oversight activities](../sources/AI%20security%20and%20control/2026-10-16/DORA%20oversight%20guide%20-%20Nonpublic%20recommendations%20and%20remedial%20timelines.md) · tier 2 · report · 2025
- [ESA Statement: Toward a consistent and risk-based approach for ICT risks from frontier AI models](../sources/AI%20security%20and%20control/2026-10-16/ESAs%20July%202026%20frontier%20AI%20statement%20-%20DORA%20oversight%20engagement%20and%20cyber%20risk.md) · tier 2 · report · 2026
- [IT and cybersecurity risks – key observations in 2024](../sources/AI%20security%20and%20control/2026-10-16/ECB%20IT%20risk%20observations%202024%20-%20Exit-plan%20weaknesses%20found%20in%20supervision.md) · tier 2 · report · 2024
- [Operational resilience: insights and observations one year on](../sources/AI%20security%20and%20control/2026-10-16/FCA%20operational%20resilience%202026%20-%20Self-assessment%20review%20and%20testing%20evidence%20gaps.md) · tier 2 · report · 2026
- [Outsourcing in the Asset Management Industry: Thematic Project Findings Report](../sources/AI%20security%20and%20control/2026-10-16/FCA%20asset-management%20outsourcing%20review%202013%20-%20Seventeen%20firms%20and%20unworkable%20exits.md) · tier 2 · report · 2013
- [Payment Processing Updates](../sources/AI%20security%20and%20control/2026-10-16/Yotta%20-%20Payment%20processing%20updates%20and%20reported%20recovery.md) · tier 2 · webpage · undated
- [Technology is neutral, governance is not: AI adoption in the banking sector](../sources/AI%20security%20and%20control/2026-10-16/ECB%20Machado%202026%20-%20Generative%20AI%20dependencies%20linked%20to%20DORA%20and%20exit%20risk.md) · tier 2 · post · 2026
- [DMM Bitcoin からの口座・預かり資産移管について](../sources/AI%20infrastructure%20security/2026-10-17/SBI%20VC%20Trade%20-%20DMM%20Account%20and%20Asset%20Transfer%20Agreement%202024.md) · tier 3 · report · 2024
- [Final Notice - TSB Bank plc](../sources/AI%20security%20and%20control/2026-10-16/Final%20Notice%20-%20TSB%20Bank%20plc%20-%20FCA%202022.md) · tier 3 · report · 2022
- [Final report: EBA Guidelines on the sound management of third-party risk regarding non-ICT services](../sources/AI%20security%20and%20control/2026-10-16/EBA%20third-party%20guidelines%202026%20-%20Non-ICT%20scope%20and%20pending%20application.md) · tier 3 · report · 2026
- [Frontier AI: Harness engineering](../sources/AI%20security%20and%20control/2026-10-16/Bank%20of%20England%20harness%20engineering%202026%20-%20Model%20flexibility%20without%20a%20new%20rule.md) · tier 3 · post · 2026
- [In the Matter of Thread Bank — Order Terminating Consent Order FDIC-24-0022b](../sources/AI%20security%20and%20control/2026-10-16/Thread%20Bank%20-%20FDIC%20termination%20of%20consent%20order%20December%202025.md) · tier 3 · standard · 2025
- [OCC Delivers on Community Bank Comeback, Reduces Burden for Third-Party Risk Management](../sources/AI%20security%20and%20control/2026-10-16/OCC%20September%202026%20-%20Proposed%20third-party%20guidance%20remains%20a%20proposal.md) · tier 3 · webpage · 2026
- [Outsourcing and third party risk management](../sources/AI%20security%20and%20control/2026-10-16/Outsourcing%20and%20third%20party%20risk%20management%20-%20PRA%20CP30-19.md) · tier 3 · report · 2019
- [Payments to harmed consumers by case](../sources/AI%20security%20and%20control/2026-10-16/CFPB%20payments%20directory%20-%20No%20Synapse%20distribution%20listed%20October%202026.md) · tier 3 · webpage · undated
- [Revised Guidance on Model Risk Management](../sources/AI%20security%20and%20control/2026-10-16/US%20model%20risk%20guidance%202026%20-%20Generative%20and%20agentic%20AI%20excluded%20from%20scope.md) · tier 3 · report · 2026
- [Statement by Vice Chairman Travis Hill on Notice of Proposed Rulemaking on Custodial Deposit Accounts with Transaction Features and Prompt Payment of Deposit Insurance to Depositors](../sources/AI%20security%20and%20control/2026-10-16/Travis%20Hill%20-%20Synapse%20recordkeeping%20and%20limits%20of%20deposit%20insurance.md) · tier 3 · testimony · 2024
- [Updated outsourcing and third-party risk management: central counterparties](../sources/AI%20security%20and%20control/2026-10-16/Updated%20outsourcing%20and%20third-party%20risk%20management%20-%20Central%20counterparties%202026.md) · tier 3 · webpage · 2026
- [Wholesale banks supervision](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/FCA%20wholesale-bank%20supervision%20on%20October%202025%20AWS%20disruption.md) · tier 3 · webpage · 2025
