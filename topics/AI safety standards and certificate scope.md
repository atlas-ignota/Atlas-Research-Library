---
type: topic
title: "AI safety standards and certificate scope"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI safety standards and certificate scope

**Scope.** What public standard records, committee presentations and actual certificates establish about AI-related assurance: scope, lifecycle evidence, issuer, draft status, covered artifact and system boundaries. [[Engineering assurance cases for AI safety]] covers argument quality; [[AI assurance professions and certification]] covers professional institutions; [[Regulatory change control for safety-critical systems]] covers authorization changes.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. A standard, process assessment, component certificate, product safety case and regulator approval are different records. Certifier promotion and developer explanations are not independent demonstrations of field safety.

## Overview

- **Aviation ML assurance was still subject to publication and regulatory-process boundaries.** EUROCAE's presentation reports consensus but separate approval/publication steps; FAA's issues list calls for project-specific coordination [EUROCAE f1–f4](../sources/AI%20security%20and%20control/2026-10-19/ED-324%20and%20ARP6983%20-%20Committee%20update%20September%202026.md) [FAA f1–f2](../sources/AI%20security%20and%20control/2026-10-19/FAA%20Small%20Airplane%20Issues%20List%20-%20AI%20coordination%20September%202026.md).
- **An AI-safety award may cover process or conventional supporting hardware.** SGS distinguishes Geely engineering processes from later product audits and Synopsys hardware from an AI component [Geely f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Geely%20AI%20safety%20process%20certification%20-%20SGS%20scope%20account.md) [Synopsys account f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Synopsys%20ISO%20PAS%208800%20certification%20-%20SGS%20scope%20account.md).
- **UL 4600 requires a safety argument without mandating an external certificate.** Public scope acknowledges nonexhaustive requirements; developer explanations allow internal independent assessment [UL record f1–f4](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Edition%203%20scope%20and%20publication%20status.md) [Koopman slides f1–f2](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Self-certification%20and%20component%20assessment.md).

## Facts

### Aviation development assurance and authority

- EUROCAE's September 2026 presentation reports August 24 consensus but separate Council approval/publication; the source note says the October work programme still lists a draft. Issue 1 covers bounded nonadaptive supervised ML and excludes information-security/human-factors scope; the illustrated objectives are not verified final clauses [EUROCAE f1–f4](../sources/AI%20security%20and%20control/2026-10-19/ED-324%20and%20ARP6983%20-%20Committee%20update%20September%202026.md).
- FAA's September 30, 2026 domestic small-airplane issues list directs AI/ML applicants to Policy and Standards coordination and says a means-of-compliance issue paper may be needed; it establishes no universal acceptance criteria [FAA f1–f2](../sources/AI%20security%20and%20control/2026-10-19/FAA%20Small%20Airplane%20Issues%20List%20-%20AI%20coordination%20September%202026.md).

### ISO/PAS 8800 awards and actual covered items

- SGS's October 2026 Geely account dates the announcement to June 24, 2025 and specifies AI safety engineering processes; vehicle-program certificates need further product audit. The underlying audit report was not read [SGS Geely f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Geely%20AI%20safety%20process%20certification%20-%20SGS%20scope%20account.md).
- Synopsys's January 30, 2026 certificate covers a specified DWC MACsec Security Module version against selected ISO/PAS 8800:2024 clauses. It states no time limit unless cancelled and no surveillance; integral report W18Z0001 was unavailable [certificate f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Synopsys%20DWC%20MACsec%20-%20ISO%20PAS%208800%20certificate%202026.md).
- SGS's later explanation explicitly calls that item conventional hardware IP, not an AI component, and describes an adapted out-of-context assessment. The claimed first-product milestone is promotional and not independently established [SGS Synopsys f1–f3/v1](../sources/AI%20security%20and%20control/2026-10-19/Synopsys%20ISO%20PAS%208800%20certification%20-%20SGS%20scope%20account.md).

### UL 4600 scope, evidence and assessment

- UL's catalogue identifies active Edition 3, March 17, 2023, addressing safety arguments for operation without human supervision. It says requirements are necessary but possibly insufficient and lists post-incident additions separately from 2026 proposals; only public scope was read [UL catalogue f1–f4](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Edition%203%20scope%20and%20publication%20status.md).
- Koopman's May 2023 explanation describes end-to-end data integrity, limited testing/runtime-monitoring evidence and an assessor at arms length from designers, who may be internal. It is an explanatory article, not current normative clauses [Koopman article f1–f3](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Koopman%20on%20data%20and%20monitored%20safety%20cases.md).
- Koopman's June 2023 slides permit self-certification without an external certificate and describe component interfaces including assumptions, fault models, assessment reports and possible partial clause coverage [Koopman slides f1–f2](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Self-certification%20and%20component%20assessment.md).

## Views

- Koopman emphasizes rare-event/data-bias limits and operational indicators feeding back into the safety case. These are standard-developer prescriptions rather than a measured certification effect [Koopman article v1–v2](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Koopman%20on%20data%20and%20monitored%20safety%20cases.md) [slides v1](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Self-certification%20and%20component%20assessment.md).

## Contradictions

A component certificate does not establish whole-vehicle approval; lack of an external UL 4600 certificate does not alone disprove conformance. EUROCAE consensus must not be silently converted into final publication or regulator acceptance.

## Key numbers

- January 30, 2026: issue date of the inspected Synopsys certificate, distinct from the October case-study publication [certificate f3](../sources/AI%20security%20and%20control/2026-10-19/Synopsys%20DWC%20MACsec%20-%20ISO%20PAS%208800%20certificate%202026.md).
- March 17, 2023: Edition 3 publication/ANSI approval in UL's public record [UL f1](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Edition%203%20scope%20and%20publication%20status.md).

## Open questions

## Gaps

Final normative aviation text, assessor reports, specified product configurations, surveillance outcomes, full-system acceptance records and comparative field safety effects remain unavailable.

## Sources

- [EUROCAE WG-114 Flash talk: AI in Aviation - From Innovation to Certification in the Machine Learning Era](../sources/AI%20security%20and%20control/2026-10-19/ED-324%20and%20ARP6983%20-%20Committee%20update%20September%202026.md) · tier 2 · report · 2026
- [Q3 2026 Small Airplane Issues List](../sources/AI%20security%20and%20control/2026-10-19/FAA%20Small%20Airplane%20Issues%20List%20-%20AI%20coordination%20September%202026.md) · tier 3 · report · 2026
- [Geely Auto Group: Building Certified AI Safety into Vehicle Development](../sources/AI%20security%20and%20control/2026-10-19/Geely%20AI%20safety%20process%20certification%20-%20SGS%20scope%20account.md) · tier 3 · article · 2026
- [Certificate No. FS/71/220/26/2116 — Synopsys DWC MACsec Security Module](../sources/AI%20security%20and%20control/2026-10-19/Synopsys%20DWC%20MACsec%20-%20ISO%20PAS%208800%20certificate%202026.md) · tier 3 · report · 2026
- [Synopsys: Certifying Hardware IP for AI-Enabled Vehicles](../sources/AI%20security%20and%20control/2026-10-19/Synopsys%20ISO%20PAS%208800%20certification%20-%20SGS%20scope%20account.md) · tier 3 · article · 2026
- [UL 4600 — Standard for Evaluation of Autonomous Products, Edition 3](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Edition%203%20scope%20and%20publication%20status.md) · tier 2 · standard · 2023
- [UL 4600: What to Include in an Autonomous Vehicle Safety Case](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Koopman%20on%20data%20and%20monitored%20safety%20cases.md) · tier 2 · article · 2023
- [Key Ideas: UL 4600 Safety Standard for Autonomous Vehicles](../sources/AI%20security%20and%20control/2026-10-19/UL%204600%20-%20Self-certification%20and%20component%20assessment.md) · tier 3 · report · 2023