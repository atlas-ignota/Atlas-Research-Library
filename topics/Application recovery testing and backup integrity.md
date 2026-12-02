---
type: topic
title: "Application recovery testing and backup integrity"
areas: ["AI security and control","Cyber and infrastructure resilience"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Application recovery testing and backup integrity

**Scope.** Restore-test coverage, usable backup media, functional acceptance, recovery objectives and verified correction of failed exercises. Application recovery, backup access and failure recurrence retains application rollback, surviving state, external effects and actual service restoration; Incident-response exercises and verified corrective action covers broader rehearsals.

**Read this first.** This organizes existing library source-note readings and attributed evidence transferred from [[Application recovery, backup access and failure recurrence]]. Their editions, sampling, attribution and reading limits remain attached. No primary publication, artifact or operational outcome was independently rechecked in this organizer run.

## Overview

- **Observed functional recovery can cover only a subset.** LASERS observed its included applications within eight hours; TDHCA's exercise restored two of eleven backed-up servers. Neither result certifies complete enterprise readiness. [LASERS f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-22/Disaster%20Recovery%20Process%20Modernization%20-%20LASERS%202020.md) [TDHCA f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Internal%20Audit%20of%20TDHCA%20Continuity%20of%20Operations%20Plan.md)

- **An exercise can succeed with prepared media while production-backup recovery fails.** Treasury OIG's BEPMIS test distinguishes the two; its later TCS exercise independently verified the five earlier recommendations. [Treasury OIG 2008 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/BEP%20BEPMIS%20Disaster%20Recovery%20Exercise%20Was%20Successful.md) [Treasury OIG 2007 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20-%20OIG-07-041.md)

- **A testing policy, accepted fix and successfully retested recovery path are separate findings.** GAO's Login.gov closure verifies annual output, while NARA and ANAO identify untested backup or complete-system paths. [GAO f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Login.gov%20Backup%20Testing%20-%20GAO%20Verified%20Annual%20Follow-Through.md) [NARA f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Audit%20of%20NARAs%20Data%20Backup%20Operations.md) [ANAO f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Management%20of%20Cyber%20Security%20Incidents.md)

- **Applied fixes can remain unverified when retesting is unfunded.** Wales Audit Office records three recovery failures corrected but not retested, with isolated-system tests and no annual whole-system exercise. [Aneurin Bevan 2017 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Aneurin%20Bevan%20ICT%20Follow-up%20-%20Applied%20Fixes%20Without%20Recovery%20Retests.md)

## Facts

### Restore-test coverage

- Alexey Grigorev reports restoring a nightly backup into a replica around 03:00, taking 20-30 minutes, querying it, stopping it and deleting the previous copy. The author also disables automatic execution/file writes and manually reviews Terraform plans; a recurring read test is distinct from a complete recovery exercise. [Grigorev f1-f2](../sources/AI%20security%20and%20control/2026-11-04/DataTalks%20Terraform%20Destruction%20-%20Provider%20Recovery%20and%20Retested%20Backups.md)

- LASERS Audit Services directly observed restoration and validation of the included systems within eight hours in the October 18, 2019 exercise. Its June 2020 report covers SOLARIS, Optimus, JD Edwards and Network FileShares, expressly excludes backup solutions, and finds alternate-workplace arrangements lacked formal review, approval and documentation; this is bounded application recovery, without a whole-enterprise or current-readiness result. [LASERS 2020 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-22/Disaster%20Recovery%20Process%20Modernization%20-%20LASERS%202020.md)

- Treasury OIG observed the January 20-22, 2007 TCS exercise transferring and sustaining services for all participating bureaus/components, including a full business day. It verified implementation of all five recommendations from the failed 2005 exercise. Three new recommendations, physical-security findings and outdated continuity material remained; proposed responses were accepted without later verification. This supplies observed follow-through beyond the earlier retest promise, without a current-readiness or recovery-time estimate. [Treasury OIG 2007 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20-%20OIG-07-041.md)
- Treasury OIG observed BEPMIS restoration and user checks on April 3, 2008 using specially prepared unencrypted tapes, and verified three earlier recommendations including two remote connections. Recovery from encrypted production backups failed because necessary software was absent and some files were placed incorrectly. Management's September 24 retest was a future commitment in the report, with no completed result supplied. [Treasury OIG 2008 f1-f4, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/BEP%20BEPMIS%20Disaster%20Recovery%20Exercise%20Was%20Successful.md)

- Treasury OIG's semiannual synopsis reports observed June 2004 TCS backup restoration and return to primary processing, with limited participation and a missing TEOAF backup connection. Its August 2005 follow-up account repeats OIG-06-001 below; these are one evidentiary chain, and broader participation does not establish the cause of the later failure. [Treasury OIG 2005 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20Communications%20Recovery%20-%20Limited%20Success%20and%20Unsuccessful%20Follow-up.md)
- OIG-06-001 records the TCS exercise aborted August 18, 2005: diagnostics showed no anomalies although some emails arrived three days late through administrator intervention. Management's configuration/procedure explanation and September 30, 2006 retest commitment remain distinct from independently verified causes or a completed successful retest. [Treasury OIG-06-001 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20Exercise%20-%20Aborted%20Failover%20and%20Planned%20Retest%20(2005).md)

- Treasury OIG observes the February 12, 2011 recovery/return exercise for eight applications and gives a favorable overall assessment. GWA and SAM each miss one of three independent reconstitution objectives after a failed file transfer. Management reports an April 14, 2012 fix; OIG accepts it only if implemented as described, without an observed successful retest or complete metrics/result documentation. [Treasury OIG 2012 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Treasury%20Web%20Application%20Infrastructure%20-%20Recovery%20Success%20and%20Aborted%20Objectives.md)
- The FCA's 2014 RBS notice finds rollback of deployed Version 2A to Version 1 untested and test queues unrepresentative. Digital Banking could remain technically available with login failures/incorrect balances; Ulster Bank NI's channel was not fully functional for twenty days through July 9, 2012. The 2010 internal audit also lacked a complete audit trail, undisclosed in its final report; FCA still judges the incident response satisfactory. [FCA 2014 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/RBS%20IT%20Incident%20-%20Tested%20Rollback%20and%20Functional%20Recovery.md)

- GAO's June 2025 Login.gov audit distinguished regular backups and an updated testing policy from demonstrated implementation. Its tracker, checked October 20, 2026, records closure after verification of June 2025 and June 2026 annual test output. The underlying outputs were not inspected by the library reader, and the tracker does not report end-to-end restoration or recovery-time/recovery-point performance ([GAO f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Login.gov%20Backup%20Testing%20-%20GAO%20Verified%20Annual%20Follow-Through.md)).
- SSA OIG observed the February 28-March 2, 1997 COMDISCO exercise re-establish processing/network environments without completing online and batch application testing. Across four exercises since December 1993, six of twelve critical workload areas had been tested; tested did not mean successful. Stress tests lacked documented performance standards and omitted database-update transactions, so their throughput was not a comparable production benchmark. SSA's agreement and planned action did not verify correction ([SSA OIG 1997 f1-f3, v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/SSA%20Recovery%20Testing%20-%20Restored%20Infrastructure%20Was%20Not%20Functional%20Recovery.md)).

- DHS OIG and verification-and-validation contractors observed disaster-recovery tests during November 2003–December 2004 fieldwork. Component C restored operations, but one critical system exceeded its business-impact-analysis recovery-time requirement. The selected, redacted historical audit demonstrates restoration and a missed objective, without establishing current department-wide readiness. [DHS OIG 2005 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Disaster%20Recovery%20Planning%20for%20DHS%20Information%20Systems%20Needs%20Improvement.md).
- TDHCA's internal audit directly observed the FY2020 exercise; the October 2020 test restored two of eleven DIR-backed-up servers and included staff checks of data and application functionality. This is observed subset recovery, rather than a complete critical-system or whole-agency exercise. [TDHCA COOP audit f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Internal%20Audit%20of%20TDHCA%20Continuity%20of%20Operations%20Plan.md).

- TVA OIG's February 2026 audit found required backup/recovery plans absent at all four judgmentally selected gas plants out of seventeen. All four made periodic backups and staff at one reported a recovery, without independently observed timing or integrity results; the selection does not establish fleet-wide prevalence. [TVA OIG 2026 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Backup%20and%20Recovery%20of%20Operational%20Technology%20-%20Gas%20Operations.md)

- NARA OIG's 2013 audit finds none of three support contractors regularly tested restoring backup tapes; cited file-restoration examples used other media. Custody/shipment records show roughly monthly rather than weekly offsite rotation in 2012. Successful backup jobs therefore did not establish usable offsite restoration, and the historical audit supplies no present-posture finding. [NARA backup audit 2013 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Audit%20of%20NARAs%20Data%20Backup%20Operations.md)
- ANAO's 2024 AUSTRAC/Services Australia audit judges both incident-management arrangements partly effective. AUSTRAC lacked complete-system disaster testing and Services Australia did not test common-point-in-time restoration; sampled triage/investigation timings measure response activity, rather than containment or restored service. [Management of Cyber Security Incidents 2024 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Management%20of%20Cyber%20Security%20Incidents.md)

- Newfoundland and Labrador's March 2023 retrospective says most critical/priority systems were restored or rebuilt from backups by December 5, 2021. Its restoration process includes scans, clinical validation and user acceptance testing until identified applications return, but supplies no final completion date, application denominator or independent test outputs. Staged service restoration and continuing security enhancements do not establish complete eradication. [Newfoundland and Labrador 2023 f1-f2; v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Newfoundland%20Health%20-%20Restoration%20and%20Continuing%20Remediation.md)

- Western Australia’s 2021–22 audit cycle finds 63% meeting a business-continuity maturity benchmark. Thirty-nine of 61 entities received capability assessments; 61 is not the 63% denominator. One entity invoked an untested plan during an outage, with unclear responsibilities and missed allowed-outage/data-recovery objectives. These are control assessments and one actual-event case. [WA systems audit 2023 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/WA%20Systems%20Audit%202021-22%20-%20Untested%20Recovery%20and%20Missed%20Objectives.md)

- Wales Audit Office finds three Aneurin Bevan systems failed recovery and received fixes without retests because resources were short. Tests ran in isolation, with no annual full-system recovery exercise; preparing a schedule is rated Implemented while recovery-plan testing is only Good progress. The report's 44-system/untested counts disagree between sections, so no consistent success denominator is established. [Aneurin Bevan ICT follow-up 2017 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Aneurin%20Bevan%20ICT%20Follow-up%20-%20Applied%20Fixes%20Without%20Recovery%20Retests.md)

## Views

- Wales Audit Office rates a prepared testing schedule Implemented but recovery-plan testing Good progress, recommending continued testing and follow-through. The ratings concern different completion endpoints. [Aneurin Bevan 2017 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Aneurin%20Bevan%20ICT%20Follow-up%20-%20Applied%20Fixes%20Without%20Recovery%20Retests.md)

## Contradictions

- The Aneurin Bevan report says 44 systems were tested and three were untested in one passage, identifies 44 requiring testing elsewhere, and calls six untested in its summary. A common denominator is unresolved; these figures are not silently reconciled. [Aneurin Bevan 2017 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Aneurin%20Bevan%20ICT%20Follow-up%20-%20Applied%20Fixes%20Without%20Recovery%20Retests.md)

## Key numbers

- LASERS: included systems restored and validated within eight hours in the October 18, 2019 observed exercise; backup solutions were excluded. [LASERS f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-22/Disaster%20Recovery%20Process%20Modernization%20-%20LASERS%202020.md)
- TDHCA: two of eleven DIR-backed-up servers restored in the observed October 2020 exercise. [TDHCA f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Internal%20Audit%20of%20TDHCA%20Continuity%20of%20Operations%20Plan.md)
- Aneurin Bevan: three named systems failed recovery; fixes had not been retested. [Aneurin Bevan f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Aneurin%20Bevan%20ICT%20Follow-up%20-%20Applied%20Fixes%20Without%20Recovery%20Retests.md)

## Open questions

See the linked parent and neighbouring topics for existing agenda questions. No new Q-note was created.

## Gaps

No combined record here certifies current complete-system recovery, independently intact backups, all user functions and verified closure of every earlier failure.

## Sources
- [Follow-up Review of Information and Communication Technology Audits – Assessment of Progress – Aneurin Bevan University Health Board](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Aneurin%20Bevan%20ICT%20Follow-up%20-%20Applied%20Fixes%20Without%20Recovery%20Retests.md) · tier 1 · report · 2017
- [INFORMATION TECHNOLOGY: BEP BEPMIS Disaster Recovery Exercise Was Successful](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/BEP%20BEPMIS%20Disaster%20Recovery%20Exercise%20Was%20Successful.md) · tier 1 · report · 2008
- [Identity Verification: GSA Should Demonstrate Its Implementation of Policies for Testing Data Backups on Login.gov](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Login.gov%20Backup%20Testing%20-%20GAO%20Verified%20Annual%20Follow-Through.md) · tier 1 · report · 2025
- [Disaster Recovery Planning for DHS Information Systems Needs Improvement (Redacted)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Disaster%20Recovery%20Planning%20for%20DHS%20Information%20Systems%20Needs%20Improvement.md) · tier 1 · report · 2005
- [Internal Audit of TDHCA Continuity of Operations Plan (COOP)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Internal%20Audit%20of%20TDHCA%20Continuity%20of%20Operations%20Plan.md) · tier 1 · report · 2021
- [Backup and Recovery of Operational Technology – Gas Operations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Backup%20and%20Recovery%20of%20Operational%20Technology%20-%20Gas%20Operations.md) · tier 1 · report · 2026
- [Audit of NARA’s Data Backup Operations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Audit%20of%20NARAs%20Data%20Backup%20Operations.md) · tier 1 · report · 2013
- [Management of Cyber Security Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Management%20of%20Cyber%20Security%20Incidents.md) · tier 1 · report · 2024
- [Cyberattack on the Newfoundland and Labrador Health Care System: Overview](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Newfoundland%20Health%20-%20Restoration%20and%20Continuing%20Remediation.md) · tier 1 · report · 2023
- [Information Systems Audit – State Government 2021-22](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/WA%20Systems%20Audit%202021-22%20-%20Untested%20Recovery%20and%20Missed%20Objectives.md) · tier 1 · report · 2023
- [How I Dropped Our Production Database and Now Pay 10% More for AWS](../sources/AI%20security%20and%20control/2026-11-04/DataTalks%20Terraform%20Destruction%20-%20Provider%20Recovery%20and%20Retested%20Backups.md) · tier 2 · webpage · 2026
- [2009 Disaster Recovery Process Modernization](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-22/Disaster%20Recovery%20Process%20Modernization%20-%20LASERS%202020.md) · tier 2 · report · 2020
- [INFORMATION TECHNOLOGY: Treasury Successfully Demonstrated its TCS Disaster Recovery Capability (REDACTED VERSION)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20-%20OIG-07-041.md) · tier 2 · report · 2007
- [Semiannual Report To The Congress, April 1, 2005 – September 30, 2005](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20Communications%20Recovery%20-%20Limited%20Success%20and%20Unsuccessful%20Follow-up.md) · tier 2 · report · 2005
- [INFORMATION TECHNOLOGY: The TCS Disaster Recovery Exercise Was Not Successful](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Treasury%20TCS%20Disaster%20Recovery%20Exercise%20-%20Aborted%20Failover%20and%20Planned%20Retest%20(2005).md) · tier 2 · report · 2005
- [INFORMATION TECHNOLOGY: Financial Management Service Successfully Demonstrated Recovery Capability for Treasury Web Application Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/Treasury%20Web%20Application%20Infrastructure%20-%20Recovery%20Success%20and%20Aborted%20Objectives.md) · tier 2 · report · 2012
- [Final Notice: Royal Bank of Scotland Plc, National Westminster Bank Plc, Ulster Bank Ltd](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/RBS%20IT%20Incident%20-%20Tested%20Rollback%20and%20Functional%20Recovery.md) · tier 2 · report · 2014
- [Evaluation of the Social Security Administration's Back-up and Recovery Testing of Its Automated Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/SSA%20Recovery%20Testing%20-%20Restored%20Infrastructure%20Was%20Not%20Functional%20Recovery.md) · tier 2 · report · 1997
