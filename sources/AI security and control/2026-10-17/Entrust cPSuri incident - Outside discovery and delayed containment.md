---
type: "source"
kind: "webpage"
title: "Entrust: EV TLS Certificate cPSuri missing (Bug 1883843)"
author: ["van Brouwershaven, Paul","Entrust"]
issued: "2024-03-06"
publisher: "Mozilla Bugzilla"
link: "https://bugzilla.mozilla.org/show_bug.cgi?id=1883843"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Entrust: EV TLS Certificate cPSuri missing (Bug 1883843)

**Provenance.** The public incident thread underlying the 2024 scrutiny, found through Chrome/Mozilla decision records. Read initial report, comment 4, updated timeline and subsequent acknowledgments. Thread contains multiple speakers: facts below identify Entrust's account separately from root-programme objections.

**Who is behind it.** Entrust staff filed and updated the report after an outside notification. Commercial incentives favored avoiding disruptive revocation. Ryan Dickson is identified as reporting in a personal capacity; filing authorship is therefore not a self-discovery indicator. Community comments are not automatically browser findings.

## Facts

- External notification: "13:00 Report received from Ryan Dickson (in a personal capacity)" on 2024-03-04 (initial Timeline, UTC). Entrust's original account of the report; not independent verification of the private communication. ^f1
- Confirmation: "10:42 Mis-issuance confirmed" on 2024-03-05 (Timeline, UTC). This is confirmation, separate from first awareness. Original CA report. ^f2
- Public disclosure: "08:00 Publication of this incident report" on 2024-03-06 (Timeline, UTC). Original CA report; 43 hours after the stated external notice, calculated from f1. ^f3
- Continued issuance was explicit: "We have not stopped issuance" (comment 4, March 2024). The CA initially said it did not plan to revoke and argued standards inconsistency and subscriber impact. Original CA position, not an approved exception. ^f4
- Updated timeline: "21:40 We stopped issuing miss-issued certificates and fixed the EV certificate profile" on 2024-03-18 (updated Timeline, UTC). Later text acknowledges issuance should have stopped while standards questions were discussed. Original CA account, as updated in March 2024. ^f5

## Views

- Entrust initially regarded the requirements as misaligned and argued that revocation would impose unnecessary harm (comment 4). It subsequently conceded that it should have stopped issuing affected certificates sooner. The changing position is part of the incident record, rather than a browser endorsement of the original rationale. ^v1

## Summary

The missing cPSuri issue is a useful example of why the actor who opens a public report must be distinguished from the actor who discovered the problem. An outside report preceded Entrust's confirmation and publication. The public report then became a place where continued issuance, revocation obligations and the interpretation of requirements were contested. Entrust eventually fixed the issuance profile and accepted that it should have stopped affected issuance earlier.

The chronology separates rapid initial disclosure from substantially later containment. Neither the existence of a report nor an argument that the defect posed little practical security harm demonstrated compliance with the applicable rule. Certificate totals changed as scope was corrected and as issuance continued; this note avoids treating any one early count as a settled final total. Later decisions considered the cumulative pattern and Entrust's response, rather than this syntax issue alone.

## Key numbers

- External notice March 4; confirmation March 5; publication March 6; affected issuance stopped March 18, 2024 (UTC timestamps above).

## Methods and limits

CA timeline and public discussion, not a forensic reconstruction of private email or every issuance. This is a 2024 trigger, not the first-ever Entrust incident. Certificate counts and corrected reports require a date and corpus definition.
