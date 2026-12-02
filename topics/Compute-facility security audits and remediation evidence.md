---
type: topic
title: "Compute-facility security audits and remediation evidence"
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Compute-facility security audits and remediation evidence

**Scope.** Government and research-facility audit findings on cloud/server inventories, log review, shared responsibility, physical access and the status of corrective action. [[Cloud-provider safeguards and enforcement coverage]] covers providers' controls on customer workloads; [[Security assessor accreditation and performance]] covers assessor qualification; [[Physical theft and penetration of datacentres]] covers facility-intrusion cases; [[Auditing model-weight custody and retirement]] covers model-custody assurance.

**Read this first.** These are attributed source-note readings of selected official audits, with different organizational units and methods. The organizer did not reopen primary reports, inspect private records or rerun tests. Inventory shortfalls, missing implementation evidence, illustrative access tests and completed remediation are distinct findings.

## Overview

- **FDIC OIG tests a scoped detection path while deliberately excluding live isolation.** Its 45/50 missing-notable-event result is neither an all-sensor attack-success rate nor observed recovery; planned response steps and verified execution remain distinct. [FDIC OIG 2026 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/FDIC%20Incident%20Detection%20-%20Emulation%20Scope%20and%20Unverified%20Response.md)

- **Independent audits identify incomplete inventories and unverified coverage claims.** DOE OIG finds 227 cloud systems against 103 initially known centrally; VAGO tests four agencies claiming complete discovery coverage and finds none configured for the entire network. [DOE OIG 2023 f1](../sources/AI%20infrastructure%20security/2026-10-20/Security%20over%20Cloud%20Computing%20Technologies%20at%20Select%20Department%20of%20Energy%20Locations.md), [VAGO 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/VAGO%20Server%20Inventory%20Audit%20-%20Claimed%20Coverage%20and%20Verified%20Settings.md)
- **Documented procedures and agreed corrective plans can lack execution evidence.** GAO finds missing VA provider-log collection/review evidence; NASA OIG distinguishes resolved recommendations from closure after completion and verification. [GAO 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Selected%20Agencies%20Need%20to%20Better%20Protect%20Cloud%20Data.md), [NASA OIG 2024 f2](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20NASA's%20High-End%20Computing%20Capabilities.md)
- **Physical access tests establish bounded failures alongside management reform.** GAO obtains unauthorized access to areas of both NIST campuses but explicitly calls its covert examples illustrative and nongeneralizable. [GAO 2017 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/NIST%20Physical%20Security%20-%20Tested%20Access%20Failures%20Versus%20Procedural%20Closure.md)

- **Auditor-assessed closure can coexist with new findings.** KPMG closes nine earlier GSA findings and identifies four new ones; its public procedures do not enumerate vulnerability-level retests. [KPMG 2021 f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/GSA%202021%20Audit%20-%20Assessed%20Closure%20Versus%20Technical%20Retesting.md) Saskatchewan likewise marks the firewall process implemented with six residual rules and replacement of a discontinued analyzer still pending. [SaskBuilds f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Saskatchewan%20Data%20Centre%20-%20Firewall%20Review%20and%20Replacement%20Gaps.md)

## Facts

### Inventory completeness and tested tool settings

- TVA OIG's June 2025 reconciliation against procurement, licensing/subscription and service-access records found two of three cloud purchases identified in an earlier audit absent from the February 24 inventory. Five blank required-field cells affected four services. These selected cross-checks establish omissions, without estimating estate-wide discovery recall. [TVA OIG 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Cloud%20Inventory%20-%20TVA%20Audit%202024-17521.md)
- GAO's 2020 audit of FAA, IHS and SBA found approximately 40% of hardware devices in one agency environment had multiple identifiers, despite real-time hardware updates at all three agencies; their tools also lacked reliable remediation timestamps. The official recommendation page marked all fifteen recommendations Closed–Implemented when checked October 20, 2026, which records follow-through without measuring current inventory completeness. [GAO 2020 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/CDM%20Inventory%20-%20Duplicate%20Assets%20and%20Missing%20Remediation%20Times.md)

- TVA OIG's January 2025 audit finds cloud-hosted systems omitted from the inventory supplied for CISA scans and no documented inventory-maintenance process. Eight of 22 reviewed KEVs miss remediation timelines, corresponding to 979 vulnerability instances in reviewed scans; these units are distinct and findings concern the audited organization. [TVA OIG 2025 f1-f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Cybersecurity%20Vulnerability%20Management.md)

- NARA OIG's 2017 comparison found an acquired cloud service absent from every inventory compared and other services disappearing between annual lists. Management concurrence left the centralized-inventory recommendation open pending corrective action; the audit did not perform complete network discovery. [NARA OIG 2017 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20NARA's%20Adoption%20and%20Management%20of%20Cloud%20Computing.md)
- NASA OIG's 2017 audit found twenty services outside a thirty-service central registry: fourteen had Center approval and six lacked authorizations or security plans. Twenty-two of sixty surveys identified eighteen omissions, with auditors finding two more; central omission therefore differs from unauthorized use and the sample supplies no agency-wide discovery rate. [NASA OIG 2017 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Security%20of%20NASA's%20Cloud%20Computing%20Services.md)

- DOE OIG's five-location audit identifies 227 cloud systems where OCIO initially knew of 103; seventeen systems receive detailed review. One file-sharing service has 627 unmanaged headquarters-email accounts, 376 active and 464 GB stored, but auditors lack content access and cannot determine sensitivity. Inventory/account counts therefore do not establish exfiltration or sensitive-data contents. [DOE OIG 2023 f1-f2; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/Security%20over%20Cloud%20Computing%20Technologies%20at%20Select%20Department%20of%20Energy%20Locations.md)
- VAGO's 2025 audit finds inventories requested from ten departments and Cenitex incomplete/inaccurate. Six agencies use discovery tools; testing of four claiming full coverage finds none configured for the whole network. Entity counting changes for shared environments, and effectiveness of monitoring tools is excluded from the audit scope. [VAGO 2025 f1-f4; Methods and limits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/VAGO%20Server%20Inventory%20Audit%20-%20Claimed%20Coverage%20and%20Verified%20Settings.md)

- Federal Reserve/CFPB OIG finds two SaaS systems absent from CRC’s inventory and one of four reviewed systems authorized only after years in production. Vendor-monitoring documentation was not regularly reviewed for two of four; assessment and remediation-tracking entries were completed after fieldwork. The 2022 report distinguishes these endpoints and gives no agencywide prevalence estimate. [Board cloud audit 2022 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Federal%20Reserve%20Cloud%20Audit%20-%20Inventory%20and%20Authorization%20Gaps.md)

### Logging, customer responsibility and corrective-action status

- GAO's 2023 review covers fifteen selected cloud systems at four agencies and makes 35 recommendations. Its follow-up page, checked October 21, 2026, records implementation closure only after Agriculture supplied evidence of provider-report review and later audit-log review, and Treasury supplied evidence of assessing its own controls in addition to provider monitoring. Procedures and checklists alone had been insufficient. These are documentary closure findings for selected recommendations, with others still open; no penetration retest or incident-risk reduction is established. [GAO 2023/2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-21/Cloud%20Security%20-%20Selected%20Agencies%20Need%20to%20Fully%20Implement%20Key%20Practices.md)

- FDIC OIG's September 2025 assumed-breach tests find no SIEM notable event from the assessed endpoint logs for 45 of 50 emulations. Other tools sometimes generate events, and permissions/protection settings constrain the result. Exercise rules exclude endpoint isolation; staff document intended containment, eradication and recovery instead of executing them. Missing IRP test results and an outdated recovery plan establish documentary gaps, with eight effective control areas also reported. No later remediation retest was checked. [FDIC OIG 2026 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/FDIC%20Incident%20Detection%20-%20Emulation%20Scope%20and%20Unverified%20Response.md)

- Sikich's 2024 FDIC cloud audit judged inventory, authorization, change management and minimizing shadow IT effective, while identifying weaknesses in identity/access, secrets, patching, flaw remediation and logging. Platforms were judgmentally selected and penetration testing covered at least one hosted application per platform with tailored privileged access; the positive inventory conclusion supplies no measured discovery recall. [FDIC OIG/Sikich 2024 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20Security%20Controls%20for%20the%20FDICs%20Cloud%20Computing%20Environment.md)
- TVA OIG's semiannual record reports sixty recommendations across thirteen audits and eight evaluations without final corrective action at March 31, 2026. Its cloud-inventory and vulnerability-inventory rows give expected June 17 and June 30 completion dates, respectively; these are management forecasts, and later closure was not checked. The cloud-inventory row's date alignment was checked in extraction rather than a rendered table. [TVA OIG 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/TVA%20Semiannual%20Report%20-%20Inventory%20Follow-through%20March%202026.md)

- ANAO's 2026 Census readiness audit records 26 cleared and four conditionally cleared security-containing gates among thirty completed gates, based on ABS records/advice. Its scope expressly excludes direct operational-effectiveness testing, so gate clearance is not a tested Census protection rate. [ANAO Census 2026 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Cyber%20Security%20Readiness%20for%20the%202026%20Census.md)

- DOJ's August 2026 announcement records a $1.8 million settlement over AiNET/Deepak Jain data-center services supplied to the SEC. The alleged false certification by an assessor that did not inspect remains an allegation: DOJ expressly reports no determination of liability. [DOJ 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/AiNET%20and%20Deepak%20Jain%20-%20Data%20Center%20Certification%20Settlement.md)

- NASA HEC officials tell OIG their administrators analyze logs manually and sporadically, mainly for performance bottlenecks. OIG regards all nine recommendations as resolved pending completion and verification, with management concurring with one and partly concurring with eight. The 2024 disposition does not establish closed remediation or current posture. [NASA OIG 2024 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20NASA's%20High-End%20Computing%20Capabilities.md)
- GAO's 2026 four-agency, eight-system PaaS/SaaS audit finds State lacks provider-coordination procedures and VA supplies no evidence of collecting/reviewing provider logs or the asserted vendor exercise. A VA SaaS agreement also lacks performance-measurement and enforcement provisions. Documents/interviews support selected implementation findings; IaaS and deployment-wide effectiveness are outside scope. [GAO 2026 f1-f4; Methods and limits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Selected%20Agencies%20Need%20to%20Better%20Protect%20Cloud%20Data.md)

- KPMG's fiscal-2021 GSA audit selects ten systems from 110 and separately reports follow-up testing on four, with overlap unspecified. The auditor closes nine prior findings while identifying four new ones. This independently assessed closure uses inquiry, artifacts, observation and targeted tests; it supplies no vulnerability-level or PaaS-specific technical-retest denominator and is not a FedRAMP-provider outcome study. [KPMG 2021 f1-f2; Methods](../sources/AI%20infrastructure%20security/2026-11-05/GSA%202021%20Audit%20-%20Assessed%20Closure%20Versus%20Technical%20Retesting.md)

- Saskatchewan’s auditor marks the firewall recommendation implemented at December 31, 2024, while February 2025 observations still find six high/critical rules (previously 87) unremediated for one application. July repair was planned; the analyzer vendor’s February closure left management seeking a replacement. Process closure does not establish those later repairs or tool replacement. [SaskBuilds 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Saskatchewan%20Data%20Centre%20-%20Firewall%20Review%20and%20Replacement%20Gaps.md)

### Illustrative physical tests

- GAO's public NIST report describes unauthorized access to areas at both Gaithersburg and Boulder despite ongoing reforms. The tests are illustrative and cannot supply a general intrusion-success rate; sensitive details and a companion report remain unavailable. The public revision's survey clarification does not establish later recommendation implementation or retest success. [GAO 2017 f1-f2; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/NIST%20Physical%20Security%20-%20Tested%20Access%20Failures%20Versus%20Procedural%20Closure.md)

## Views

- NASA OIG advocates coordinated HEC governance, inventories and monitoring; DOE OIG argues provider authorization needs customer-specific controls and continuing monitoring. GAO calls for clearer NIST milestones and management responsibilities and for agency/provider coordination and SLA remedies. These are oversight recommendations, with implementation and operational effectiveness requiring separate records. [NASA OIG v1](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20NASA's%20High-End%20Computing%20Capabilities.md), [DOE OIG v1](../sources/AI%20infrastructure%20security/2026-10-20/Security%20over%20Cloud%20Computing%20Technologies%20at%20Select%20Department%20of%20Energy%20Locations.md), [NIST GAO v1](../sources/AI%20infrastructure%20security/2026-10-20/NIST%20Physical%20Security%20-%20Tested%20Access%20Failures%20Versus%20Procedural%20Closure.md), [Cloud GAO v-import-62-1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Selected%20Agencies%20Need%20to%20Better%20Protect%20Cloud%20Data.md)

## Contradictions

The audits use different samples and assurance targets; none supplies a pooled security failure rate. A resolved recommendation, a configuration test and an adversarial access test answer different questions.

## Key numbers

The source-specific counts and denominators remain attached to their findings in Facts.

## Open questions

## Gaps

- Subsequent verified closure and configuration-specific adversarial retesting.
- Complete estate inventories, current operating evidence and transfer from selected government/research sites to frontier-weight custody.

## Sources
- [Audit of NASA’s High-End Computing Capabilities](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20NASA's%20High-End%20Computing%20Capabilities.md) · tier 1 · report · 2024
- [Physical Security: NIST and Commerce Need to Complete Efforts to Address Persistent Challenges](../sources/AI%20infrastructure%20security/2026-10-20/NIST%20Physical%20Security%20-%20Tested%20Access%20Failures%20Versus%20Procedural%20Closure.md) · tier 1 · report · 2017
- [Security over Cloud Computing Technologies at Select Department of Energy Locations](../sources/AI%20infrastructure%20security/2026-10-20/Security%20over%20Cloud%20Computing%20Technologies%20at%20Select%20Department%20of%20Energy%20Locations.md) · tier 1 · report · 2023
- [AiNET Corp. and Deepak Jain Agree to Pay $1.8M to Resolve Allegations of Submitting False Claims to the U.S. Securities and Exchange Commission for Data Center Services](../sources/AI%20infrastructure%20security/2026-10-20/AiNET%20and%20Deepak%20Jain%20-%20Data%20Center%20Certification%20Settlement.md) · tier 1 · article · 2026
- [Audit of NARA’s Adoption and Management of Cloud Computing](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20NARA's%20Adoption%20and%20Management%20of%20Cloud%20Computing.md) · tier 1 · report · 2017
- [Security of NASA’s Cloud Computing Services](../sources/AI%20infrastructure%20security/2026-10-20/Security%20of%20NASA's%20Cloud%20Computing%20Services.md) · tier 1 · report · 2017
- [Cyber Security Readiness for the 2026 Census](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Cyber%20Security%20Readiness%20for%20the%202026%20Census.md) · tier 1 · report · 2026
- [Cybersecurity Vulnerability Management](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Cybersecurity%20Vulnerability%20Management.md) · tier 1 · report · 2025
- [Audit of Security Controls for the FDIC’s Cloud Computing Environment](../sources/AI%20infrastructure%20security/2026-10-20/Audit%20of%20Security%20Controls%20for%20the%20FDICs%20Cloud%20Computing%20Environment.md) · tier 1 · report · 2024
- [Cybersecurity: DHS and Selected Agencies Need to Address Shortcomings in Implementation of Network Monitoring Program](../sources/AI%20infrastructure%20security/2026-10-20/CDM%20Inventory%20-%20Duplicate%20Assets%20and%20Missing%20Remediation%20Times.md) · tier 1 · report · 2020
- [Cloud Inventory](../sources/AI%20infrastructure%20security/2026-10-20/Cloud%20Inventory%20-%20TVA%20Audit%202024-17521.md) · tier 1 · report · 2025
- [Semiannual Report: October 1, 2025–March 31, 2026](../sources/AI%20infrastructure%20security/2026-10-20/TVA%20Semiannual%20Report%20-%20Inventory%20Follow-through%20March%202026.md) · tier 1 · report · 2026
- [Cloud Security: Selected Agencies Need to Fully Implement Key Practices](../sources/AI%20infrastructure%20security/2026-10-21/Cloud%20Security%20-%20Selected%20Agencies%20Need%20to%20Fully%20Implement%20Key%20Practices.md) · tier 1 · report · 2023
- [The Board Can Strengthen Inventory and Cybersecurity Life Cycle Processes for Cloud Systems](../sources/AI%20infrastructure%20security/2026-11-05/Federal%20Reserve%20Cloud%20Audit%20-%20Inventory%20and%20Authorization%20Gaps.md) · tier 1 · report · 2022
- [Cybersecurity: Selected Agencies Need to Better Protect Cloud Data](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Selected%20Agencies%20Need%20to%20Better%20Protect%20Cloud%20Data.md) · tier 2 · report · 2026
- [Cybersecurity of IT Servers](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/VAGO%20Server%20Inventory%20Audit%20-%20Claimed%20Coverage%20and%20Verified%20Settings.md) · tier 2 · report · 2025
- [The FDIC’s Incident Detection and Response Program](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/FDIC%20Incident%20Detection%20-%20Emulation%20Scope%20and%20Unverified%20Response.md) · tier 2 · report · 2026
- [Independent Audit on the Effectiveness of the U.S. General Services Administration’s Information Security Program and Practices Report – Fiscal Year 2021](../sources/AI%20infrastructure%20security/2026-11-05/GSA%202021%20Audit%20-%20Assessed%20Closure%20Versus%20Technical%20Retesting.md) · tier 2 · report · 2021
- [SaskBuilds and Procurement - Securing the Data Centre](../sources/AI%20infrastructure%20security/2026-11-05/Saskatchewan%20Data%20Centre%20-%20Firewall%20Review%20and%20Replacement%20Gaps.md) · tier 2 · report · 2025
