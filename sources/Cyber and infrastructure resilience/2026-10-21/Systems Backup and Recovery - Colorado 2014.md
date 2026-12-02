---
type: source
kind: report
title: "Systems Backup and Recovery"
author: ["Colorado Office of the State Auditor"]
issued: 2014-11-01
publisher: "Colorado Office of the State Auditor"
link: "https://content.leg.colorado.gov/sites/default/files/documents/audits/1403p_-_systems_backup_and_recovery_it_performance_audit_october_2014_rev.pdf"
report-number: "1403P"
edition: "IT performance audit, cover October 2014; transmittal October 15, 2014"
accessed: 2026-10-21
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Systems Backup and Recovery

## Provenance
Imported from the dot escher October 21 draft and checked against the original 76-page PDF. The [official catalog](https://content.leg.colorado.gov/content/systems-backup-and-recovery) gives release date November 1, 2014; the report's cover is October and its transmittal October 15. The release date supplies issued; these dates are not silently combined. No DOI/arXiv identifier identified.

## Who is behind it
Colorado's Office of the State Auditor assessed the Governor's Office of Information Technology under government auditing standards. This is independent institutional oversight, informed by interviews, documents and control-testing. Some operational incidents and explanations are staff accounts; management's resource promises are responses to criticism, not evidence of completed remediation. The report deliberately withholds system and agency identities.

## Facts
- After an April 2013 server failure, OIT restored an unnamed department's IT system, but initial applicant information "could not be restored" because it had not been backed up; applicants had to resubmit information (printed p. 19). As reported October 2014; original auditor account of the incident, without underlying logs independently inspected. ^f1
- Auditors judgmentally selected "two essential systems and three critical systems", totaling five systems and 15 application/operating-system/database components (printed pp. 14–16). Fieldwork occurred February–August 2014. As reported October 2014; original methods disclosure, not a random statewide sample. ^f2
- Staff for three of the five systems reported that they "do not perform regular" application/OS/database restoration tests; four of five reported no regular media/hardware recovery tests (printed p. 45). Staff for two systems reported lacking "adequate hardware" for testing (printed p. 46). As reported October 2014; original audit interviews, not measured recovery-failure rates. ^f3
- The management response to recommendation 5B states "IMPLEMENTATION DATE: DECEMBER 2017." (printed p. 48). It agrees to assess hardware/resources and describes a project requiring funding. As of the October 2014 report; original future commitment, not a completed test or verified date of implementation. ^f4

## Views
- The auditors argue that unavailable or inadequately tested backups can prevent recovery to business requirements, and question why assessing/providing hardware as resources permit should take three years (printed pp. 46, 48). Management emphasizes the resources and infrastructure needed for enterprise testing. Neither supplies an observed later retest. ^v1

## Summary
The report evaluates backup and recovery governance, management and operations for a judgmental sample of systems under Colorado's central IT office. It separates applications, operating systems and databases because separate teams manage their backup processes. The resulting 15-component inspection covers five systems; it is not a prevalence estimate for all state infrastructure (f2).

A documented historical incident illustrates the difference between recovering infrastructure and recovering the information a service needs. After servers failed, backups allowed the system to be restored, yet some applicant data had never been included. Applicants had to supply information again (f1). That is a backup-coverage failure within a restoration story, rather than evidence that every restoration operation failed.

The audit also records gaps in regular recovery testing. Personnel described missing restoration tests for three sampled systems and missing media/hardware tests for four; two systems lacked adequate testing hardware (f3). These findings combine interviews and control assessment. They do not report a destructive recovery experiment, a recovery-time distribution or a statewide failure fraction.

Management agreed to address policy communication and hardware, with the latter response targeting December 2017 (f4). The auditors questioned the delay. The read report contains a promise and a disagreement about timing, not evidence that the promise was fulfilled or that a later system passed. Its value is a concrete historical account of incomplete backup scope, missing exercises and resource dependencies. Current readiness and post-remediation performance remain outside the evidence read here.

## Key numbers
- Five judgmentally selected systems; 15 separately assessed components (printed p. 14; f2).
- Staff-reported regular-testing gaps: restoration 3/5, media/hardware 4/5; hardware shortage 2/5 (printed pp. 45–46; f3).
- Hardware-response target December 2017 (printed p. 48; f4), distinct from completion.

## Methods and limits
Read cover/transmittal, printed pp. 14–16, 19 and 44–48 and official catalog. Did not read the entire report or underlying records, inspect all figures/tables, follow the catalog's separate status-report download or verify later remediation. Tier 2 reflects the historical, purposive sample and absent follow-up outcomes; no full-text archive selected. No registry retraction check is implied by bib: page.
