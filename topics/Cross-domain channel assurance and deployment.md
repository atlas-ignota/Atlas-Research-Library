---
type: topic
title: "Cross-domain channel assurance and deployment"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cross-domain channel assurance and deployment

**Scope.** Guards, separation kernels and data diodes: evaluated objects, permitted flow, content processing, proof correspondence, certification costs and site authorization. [[Formal verification of AI infrastructure]] covers other proofs; [[Model-weight and datacentre security engineering]] covers joined serving architecture.

**Read this first.** This note organizes library source records. Their reading, edition, attribution and verification limits apply; the organizer did not reopen primary publications or reproduce experiments.

## Overview

- **DoD Instruction 8540.01 separately requires authorization to operate for systems containing cross-domain solutions and risk-executive authorization of the CDS; baseline product selection alone does not authorize a site.** [DoD Instruction 8540.01: Cross Domain (CD) Policy, incorporating Ch… f2](../sources/AI%20infrastructure%20security/2026-10-16/DoDI%208540.01%20-%20Cross%20Domain%20Policy.md)

- **The 2021 Arbit 10 GbE certification describes a physical one-way TOE without logical behavior: allowed input exits without processing, so its evaluated property establishes neither content filtering nor an outbound volume cap.** [Arbit Data Diode 10 GbE: BSI-DSZ-CC-1096-2021 Certification Report f2](../sources/AI%20infrastructure%20security/2026-10-16/Arbit%20Data%20Diode%2010%20GbE%20-%20BSI%20EAL7%20certification%202021.md)

- **Owl's June 2021 vendor account gives six to nine months for lab-based security assessment after readiness review, excluding earlier engineering and subsequent deployment or site decisions.** [Cross Domain Solution Assessment & Authorization: Part 2 – Acronyms… f1](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20CDS%20assessment%20process%20-%20LBSA%20duration%20claim%202021.md)

- **The CVE-2014-2358 record describes CSRF in Fox DataDiode administrative proxy interfaces before 1.7.2 permitting hijacked administrator requests to create or remove administrators or alter permissions; it does not establish reversed optical flow.** [CVE-2014-2358: Fox DataDiode Appliance administrative cross-site re… f1](../sources/AI%20infrastructure%20security/2026-10-16/Fox%20DataDiode%20Appliance%20CSRF%20-%20CVE-2014-2358.md)

## Facts

### Qualification, authorization and evidence access

- NSA's public NCDSMO page locates detailed cross-domain documents on Intelink portals; the source note accessed neither those portals nor the actual baseline product list. [National Cross Domain Strategy & Management Office f2](../sources/AI%20infrastructure%20security/2026-10-16/NCDSMO%20-%20Public%20remit%20and%20Raise%20the%20Bar%20access%20limits.md)

- DoD Instruction 8540.01 separately requires authorization to operate for systems containing cross-domain solutions and risk-executive authorization of the CDS; baseline product selection alone does not authorize a site. [DoD Instruction 8540.01: Cross Domain (CD) Policy, incorporating Ch… f2](../sources/AI%20infrastructure%20security/2026-10-16/DoDI%208540.01%20-%20Cross%20Domain%20Policy.md)

- DoD's October 2024 cross-domain presentation places installation and accreditation testing after acquisition selection, followed by monitoring and maintenance. [Fundamentals of Cross Domain Solutions (CDS): US Department of Defe… f3](../sources/AI%20infrastructure%20security/2026-10-16/Fundamentals%20of%20Cross%20Domain%20Solutions%20-%20DoD%202024.md)

- The 2021 tactical cross-domain solicitation required a Phase I plan for NCDSMO certification targeting Common Criteria EAL above 4; it did not demonstrate a certified product or equivalence between those processes. [Machine Learning, Tactical Cross-Domain Solution, Cryptography Module f3](../sources/AI%20infrastructure%20security/2026-10-16/NAVAIR%20N212-110%20-%20RAIN%20and%20tactical%20CDS%20requirements.md)

### Evaluated object, flow and test boundaries

- Canada's 2021 Sphyrna certification summarizes successful functional/penetration tests of the diode hardware subsystem, assuming physical security and sole interconnection. The maintenance report classifies interface-cage changes as minor and uses regression testing without reevaluation; 25 Gbps interface capability is not measured application throughput. [Canadian Centre for Cyber Security 2021 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Sphyrna%20Diode%20Assurance%20-%20Tested%20Subsystem%20and%20Maintenance%20Limits.md)

- The 2007 US separation-kernel protection profile requires a Security Target-assigned metric for maximum covert-channel capacity, rather than imposing a universal bits-per-second leakage limit. [U.S. Government Protection Profile for Separation Kernels in Enviro… f2](../sources/AI%20infrastructure%20security/2026-10-16/SKPP%20-%20Separation%20Kernels%20in%20High%20Robustness%20Environments.md)

- The September 2008 government INTEGRITY-178B report says the product satisfies SKPP High Robustness while not technically satisfying an evaluation assurance level; vendor EAL6+ shorthand is not the report's exact result. [Green Hills Software INTEGRITY-178B Separation Kernel: Validation R… f1](../sources/AI%20infrastructure%20security/2026-10-16/INTEGRITY-178B%20-%20NIAP%20High%20Robustness%20validation%202008.md)

- The 2021 Arbit 10 GbE certification describes a physical one-way TOE without logical behavior: allowed input exits without processing, so its evaluated property establishes neither content filtering nor an outbound volume cap. [Arbit Data Diode 10 GbE: BSI-DSZ-CC-1096-2021 Certification Report f2](../sources/AI%20infrastructure%20security/2026-10-16/Arbit%20Data%20Diode%2010%20GbE%20-%20BSI%20EAL7%20certification%202021.md)

- The TNOR Guard certification report says evaluator sample testing covered about 21% of developer tests, with interface/subsystem testing in August 2021 and the evaluation report in March 2022; the percentage is test sampling rather than attack-detection performance. [TNOR Guard v.1.1.3: SERTIT-120 CR Certification Report f3](../sources/AI%20infrastructure%20security/2026-10-16/TNOR%20Guard%20-%20SERTIT%20certification%20and%20testing%202022.md)

- The 2002 Data Diode validation limits the TOE to NIC hardware, excluding its protocol and higher-level transfer applications. [Data Diode Version 1 and Data Diode Version 2: Validation Report f2](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20Data%20Diode%20-%20NIAP%20EAL2%20validation%202002.md)

- The 2010 Fort Fox security target states its hardware has no logic, firmware or software; vulnerabilities in Fox Core/proxy software therefore do not by themselves defeat that hardware TOE. [Fort Fox Hardware Data Diode: Security Target, Version 2.04 f2](../sources/AI%20infrastructure%20security/2026-10-16/Fort%20Fox%20Hardware%20Data%20Diode%20-%20EAL7%20Security%20Target%20boundary%202010.md)

- Owl's 2002 security target repeats unavailable Sandia testing that identified potential photodetector light emission under extreme conditions; the source note obtained no original test report or quantitative leakage result. [Owl Computing Data Diode Common Criteria Security Target (EAL2), Ve… f1](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20Data%20Diode%20-%20Security%20Target%20and%20Sandia%20physical%20test%202002.md)

### Costs and stage-specific elapsed time

- Green Hills CTO David Kleidermacher described the 2005–08 certification effort as costing millions of dollars with partial government funding; his 2009 interview gives no exact amount, price-year basis or allocation across development, evidence and assessment. [An interview with Green Hills Software’s CTO David Kleidermacher: E… f2](../sources/AI%20infrastructure%20security/2026-10-16/INTEGRITY-178B%20certification%20cost%20-%20CTO%20interview%202009.md)

- Owl's June 2021 vendor account gives six to nine months for lab-based security assessment after readiness review, excluding earlier engineering and subsequent deployment or site decisions. [Cross Domain Solution Assessment & Authorization: Part 2 – Acronyms… f1](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20CDS%20assessment%20process%20-%20LBSA%20duration%20claim%202021.md)

- The FY2021 defense working-capital-fund schedule defines its cross-domain one-time implementation fee as covering development, certification and deployment of Structured File Transfer and Web Service filters, so certification-only costs cannot be isolated. [Defense Working Capital Fund, Defense-Wide: Fiscal Year 2021 Budget… f3](../sources/AI%20infrastructure%20security/2026-10-16/DISA%20cross-domain%20filter%20rates%20-%20FY2021%20budget.md)

- The 2014 cross-domain testing thesis reports one unsuccessful Common Criteria evaluation consuming nearly 1.5 years and over a million dollars; it does not supply the historical price-year basis or a successful certificate purchase price. [Security test and evaluation of cross domain systems f1](../sources/AI%20infrastructure%20security/2026-10-16/Security%20Test%20and%20Evaluation%20of%20Cross%20Domain%20Systems%20-%20Loughry.md)

### Proof correspondence, abstraction and unfinished obligations

- The 2004 intrinsic-partitioning account reports NSA's March 2004 code-to-spec review connecting a handwritten model to trusted microcode; this review was distinct from machine-checked theorem replay. [A Summary of Intrinsic Partitioning Verification f2](../sources/AI%20infrastructure%20security/2026-10-16/A%20Summary%20of%20Intrinsic%20Partitioning%20Verification%20-%20AAMP7.md)

- The AAMP7G chapter's abstract describes proving trusted microcode implements a separation specification in accordance with EAL7 requirements; the source note read no chapter-level certification result or whole-guard proof. [Formal Verification of Partition Management for the AAMP7G Micropro… f1](../sources/AI%20infrastructure%20security/2026-10-16/Formal%20Verification%20of%20Partition%20Management%20for%20the%20AAMP7G%20Microprocessor.md)

- COVERN's 2018 case abstracts an implemented shared-memory ring buffer into a single-place buffer and leaves its proof to future work; its model covers two relative network classifications and omits later keyboard-hotkey switching. [COVERN: A Logic for Compositional Verification of Information Flow … f3](../sources/AI%20infrastructure%20security/2026-10-16/COVERN%20-%20seL4%20CDDC%20design%20verification%20and%20limits.md)

- The 2016 cross-domain desktop-compositor paper models its verified hardware design at a relatively high abstraction level, including abstracted video processing. [The cross domain desktop compositor f2](../sources/AI%20infrastructure%20security/2026-10-16/The%20Cross%20Domain%20Desktop%20Compositor%20-%20hardware%20prototype%202016.md)

### Management flaws, alternate channels and corrected versions

- The CVE-2014-2358 record describes CSRF in Fox DataDiode administrative proxy interfaces before 1.7.2 permitting hijacked administrator requests to create or remove administrators or alter permissions; it does not establish reversed optical flow. [CVE-2014-2358: Fox DataDiode Appliance administrative cross-site re… f1](../sources/AI%20infrastructure%20security/2026-10-16/Fox%20DataDiode%20Appliance%20CSRF%20-%20CVE-2014-2358.md)

- Fox's Core vulnerability report says path traversal applies when file transfers are enabled; derivative CVE-2022-47526 describes arbitrary downstream writes potentially yielding code execution as that node's user. [Software Vulnerability Report — Vulnerabilities in the Fox DataDiod… f2](../sources/AI%20infrastructure%20security/2026-10-16/Fox%20DataDiode%20Core%20-%202022%20audit%20vulnerabilities%20and%20fixes.md)

- NSA testing of XTS-400/STOP 6.1.E release candidate rc1 found design and code flaws requiring correction, according to the March 2005 validation report; these were pre-final-evaluation defects rather than a post-certification exploit. [BAE Systems Information Technology, LLC XTS-400 / STOP 6.1.E: Valid… f2](../sources/AI%20infrastructure%20security/2026-10-16/XTS-400%20STOP%206.1.E%20-%20NSA%20evaluation%20found%20and%20corrected%20flaws.md)

- The 2015 spare-parts data-diode demonstration used a concealed GSM/USB HID device for inbound control and the permitted diode path for output, rather than reversing the optical link. [Building and Breaking the Protection Provided by an Optical Data Di… f1](../sources/AI%20infrastructure%20security/2026-10-16/Building%20and%20Breaking%20an%20Optical%20Data%20Diode%20-%20ANSTO%20lab%20demonstration.md)

- The 2024 MagiCtwin Diode deployment advisory explicitly says conformity does not guarantee protection from high-attack-potential adversaries, including intelligence services, organized crime or capable researchers. [BSPA Assessment of MagiCtwin Diode: Deployment Advisory, Version 2.1 f2](../sources/AI%20infrastructure%20security/2026-10-16/MagiCtwin%20Diode%20-%20Dutch%20BSPA%20deployment%20advisory%202024.md)

## Views

### Evaluated object, flow and test boundaries

- The UK's NCSC recommends hardware structural verification of untrusted content before trusted-side parsing, arguing that crossing a diode does not make input safe; it reports no measured risk-reduction percentage. [Principle 5: Harden your OT boundary v1](../sources/AI%20infrastructure%20security/2026-10-16/NCSC%20-%20Diode%20directionality%20and%20unsafe%20parser%20architectures%202026.md)

## Contradictions

The records use different populations, legal statuses and endpoints. No additional direct contradiction is identified in this organizing pass.

## Key numbers

- **6–9 months.** Owl’s claimed lab security assessment after readiness, excluding earlier engineering and later deployment. [Cross Domain Solution Assessment & Authorization: Part 2 – Acronyms… f1](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20CDS%20assessment%20process%20-%20LBSA%20duration%20claim%202021.md)

- **About 21%.** TNOR evaluator sampling of developer tests, rather than attack-detection performance. [TNOR Guard v.1.1.3: SERTIT-120 CR Certification Report f3](../sources/AI%20infrastructure%20security/2026-10-16/TNOR%20Guard%20-%20SERTIT%20certification%20and%20testing%202022.md)

## Open questions

## Gaps

Current restricted baseline lists, total integration costs, deployed configuration coverage and maintained end-to-end leakage or content-control guarantees were not obtained. Physical directionality, management software and alternate communications paths need distinct assurance boundaries.

## Sources

- [Arbit Data Diode 10 GbE: BSI-DSZ-CC-1096-2021 Certification Report](../sources/AI%20infrastructure%20security/2026-10-16/Arbit%20Data%20Diode%2010%20GbE%20-%20BSI%20EAL7%20certification%202021.md) · tier 1 · report · 2021
- [BAE Systems Information Technology, LLC XTS-400 / STOP 6.1.E: Validation Report](../sources/AI%20infrastructure%20security/2026-10-16/XTS-400%20STOP%206.1.E%20-%20NSA%20evaluation%20found%20and%20corrected%20flaws.md) · tier 1 · report · 2005
- [Data Diode Version 1 and Data Diode Version 2: Validation Report](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20Data%20Diode%20-%20NIAP%20EAL2%20validation%202002.md) · tier 1 · report · 2002
- [DoD Instruction 8540.01: Cross Domain (CD) Policy, incorporating Change 1](../sources/AI%20infrastructure%20security/2026-10-16/DoDI%208540.01%20-%20Cross%20Domain%20Policy.md) · tier 1 · standard · 2015
- [Fundamentals of Cross Domain Solutions (CDS): US Department of Defense Perspective](../sources/AI%20infrastructure%20security/2026-10-16/Fundamentals%20of%20Cross%20Domain%20Solutions%20-%20DoD%202024.md) · tier 1 · report · 2024
- [Green Hills Software INTEGRITY-178B Separation Kernel: Validation Report](../sources/AI%20infrastructure%20security/2026-10-16/INTEGRITY-178B%20-%20NIAP%20High%20Robustness%20validation%202008.md) · tier 1 · report · 2008
- [Security test and evaluation of cross domain systems](../sources/AI%20infrastructure%20security/2026-10-16/Security%20Test%20and%20Evaluation%20of%20Cross%20Domain%20Systems%20-%20Loughry.md) · tier 1 · report · 2014
- [TNOR Guard v.1.1.3: SERTIT-120 CR Certification Report](../sources/AI%20infrastructure%20security/2026-10-16/TNOR%20Guard%20-%20SERTIT%20certification%20and%20testing%202022.md) · tier 1 · report · 2022
- [U.S. Government Protection Profile for Separation Kernels in Environments Requiring High Robustness, Version 1.03](../sources/AI%20infrastructure%20security/2026-10-16/SKPP%20-%20Separation%20Kernels%20in%20High%20Robustness%20Environments.md) · tier 1 · standard · 2007
- [Sphyrna Security Unidirectional Gateway - Data Diode Identifier: 2010-UG100-SSI](../sources/AI%20infrastructure%20security/2026-10-20/Sphyrna%20Diode%20Assurance%20-%20Tested%20Subsystem%20and%20Maintenance%20Limits.md) · tier 1 · report · 2021
- [A Summary of Intrinsic Partitioning Verification](../sources/AI%20infrastructure%20security/2026-10-16/A%20Summary%20of%20Intrinsic%20Partitioning%20Verification%20-%20AAMP7.md) · tier 2 · paper · 2004
- [BSPA Assessment of MagiCtwin Diode: Deployment Advisory, Version 2.1](../sources/AI%20infrastructure%20security/2026-10-16/MagiCtwin%20Diode%20-%20Dutch%20BSPA%20deployment%20advisory%202024.md) · tier 2 · report · 2024
- [COVERN: A Logic for Compositional Verification of Information Flow Control](../sources/AI%20infrastructure%20security/2026-10-16/COVERN%20-%20seL4%20CDDC%20design%20verification%20and%20limits.md) · tier 2 · paper · 2018
- [Defense Working Capital Fund, Defense-Wide: Fiscal Year 2021 Budget Estimates, Operating and Capital Budgets — Cross Domain Rates](../sources/AI%20infrastructure%20security/2026-10-16/DISA%20cross-domain%20filter%20rates%20-%20FY2021%20budget.md) · tier 2 · report · 2020
- [Formal Verification of Partition Management for the AAMP7G Microprocessor](../sources/AI%20infrastructure%20security/2026-10-16/Formal%20Verification%20of%20Partition%20Management%20for%20the%20AAMP7G%20Microprocessor.md) · tier 2 · paper · 2010
- [Fort Fox Hardware Data Diode: Security Target, Version 2.04](../sources/AI%20infrastructure%20security/2026-10-16/Fort%20Fox%20Hardware%20Data%20Diode%20-%20EAL7%20Security%20Target%20boundary%202010.md) · tier 2 · report · 2010
- [Machine Learning, Tactical Cross-Domain Solution, Cryptography Module](../sources/AI%20infrastructure%20security/2026-10-16/NAVAIR%20N212-110%20-%20RAIN%20and%20tactical%20CDS%20requirements.md) · tier 2 · report · 2021
- [Owl Computing Data Diode Common Criteria Security Target (EAL2), Version 4.0](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20Data%20Diode%20-%20Security%20Target%20and%20Sandia%20physical%20test%202002.md) · tier 2 · report · 2002
- [Principle 5: Harden your OT boundary](../sources/AI%20infrastructure%20security/2026-10-16/NCSC%20-%20Diode%20directionality%20and%20unsafe%20parser%20architectures%202026.md) · tier 2 · webpage · 2026
- [Software Vulnerability Report — Vulnerabilities in the Fox DataDiode Core software](../sources/AI%20infrastructure%20security/2026-10-16/Fox%20DataDiode%20Core%20-%202022%20audit%20vulnerabilities%20and%20fixes.md) · tier 2 · webpage · undated
- [The cross domain desktop compositor](../sources/AI%20infrastructure%20security/2026-10-16/The%20Cross%20Domain%20Desktop%20Compositor%20-%20hardware%20prototype%202016.md) · tier 2 · paper · 2016
- [An interview with Green Hills Software’s CTO David Kleidermacher: EAL6+ certification boosts confidence for Green Hills, world’s security](../sources/AI%20infrastructure%20security/2026-10-16/INTEGRITY-178B%20certification%20cost%20-%20CTO%20interview%202009.md) · tier 3 · article · 2009
- [Building and Breaking the Protection Provided by an Optical Data Diode Using Spare Parts](../sources/AI%20infrastructure%20security/2026-10-16/Building%20and%20Breaking%20an%20Optical%20Data%20Diode%20-%20ANSTO%20lab%20demonstration.md) · tier 3 · paper · 2015
- [Cross Domain Solution Assessment & Authorization: Part 2 – Acronyms, Assessments, and Everything in Between](../sources/AI%20infrastructure%20security/2026-10-16/Owl%20CDS%20assessment%20process%20-%20LBSA%20duration%20claim%202021.md) · tier 3 · post · 2021
- [CVE-2014-2358: Fox DataDiode Appliance administrative cross-site request forgery](../sources/AI%20infrastructure%20security/2026-10-16/Fox%20DataDiode%20Appliance%20CSRF%20-%20CVE-2014-2358.md) · tier 3 · webpage · 2014
- [National Cross Domain Strategy & Management Office](../sources/AI%20infrastructure%20security/2026-10-16/NCDSMO%20-%20Public%20remit%20and%20Raise%20the%20Bar%20access%20limits.md) · tier 3 · webpage · undated
