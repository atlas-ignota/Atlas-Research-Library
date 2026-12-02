---
type: "source"
kind: "report"
title: "Google Trust Services: Incorrect revocation data temporarily served for GTS Y3 & Y4"
author: ["Warner, Andy"]
issued: "2020-05-01"
publisher: "Mozilla Bugzilla, CA Certificate Compliance"
link: "https://bugzilla.mozilla.org/show_bug.cgi?id=1634795"
edition: "Bug 1634795; description and comments through final closure"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control","Cyber and infrastructure resilience"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Google Trust Services: Incorrect revocation data temporarily served for GTS Y3 & Y4

**Provenance.** Imported from dot escher's Google Trust Services - Revocation Data Overwritten by an Older Batch.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Complete substantive description/timeline, comments 1–7 and closure; original HTML opening-date attribute inspected. Import qualifications: Draft says filing date unavailable, but raw original HTML states Opened 2020-05-01 15:08 PDT. Set issued 2020-05-01. Normalize incident-report kind to report or webpage. Correct CRL and OCSP completion times are separate facts; context supplies second exact original quote.

**Who is behind it.** Google Trust Services' Andy Warner self-reports the incident and remediation; Mozilla trust-program participants publicly query progress. Operator has compliance/reputation interests; funding not checked.

## Facts

- Google reports an older pre-generated revocation batch overwrote newer data for two subordinate CA certificates. Exact excerpt: "2020-04-08 14:55 UTC – “Batch 2” is installed, overwriting revocation data produced on 2020-01-31 for old GTS Y3 and old GTS Y4, effectively un-revoking them." (Description, timeline). As of 2020-04-08; Original operator incident report. ^f1
- The operator reports correct CRL rollout finished at 18:31 UTC onApril17, 2020. Exact excerpt: "2020-04-17 18:31 UTC – The rollout of the correct CRLs finishes and the correct CRLs are now being served." (Description, timeline). As of 2020-04-17/18; Original operator-reported milestones. ^f2
- Correct OCSP response rollout finished at 01:25 UTC onApril18, 2020, later than the CRL rollout. Exact excerpt: "2020-04-18 01:25 UTC – Rollout of the correct OCSP responses finishes and the correct OCSP responses for old GTS Y3 and GTS Y4 are now being served." (Description, timeline). As of 2020-04-18 operator milestone; accessed2026-10-20; Original Google Trust Services incident report. ^f3

## Views

- Andy Warner for Google Trust Services: Reject state-regressing revocation updates, including revoked-to-good transitions and older data overwrites. Reasoning: Pre-generated batches and constrained manual review let outdated data replace a valid revocation state. Confidence/limits: Comment6 says mitigations complete/exercised, without quantified efficacy test. ^v1

## Summary

Google Trust Services reports that an older pre-generated revocation batch installed April 8, 2020 overwrote newer data for two subordinate CA certificates, effectively reversing their revoked state. Internal review detected the problem April 17; the operator reports correct CRL rollout completed that evening and OCSP rollout early April 18. Proposed safeguards reject older updates, removed revoked entries and revoked-to-good transitions. Warner later reports all mitigations complete. The public record documents operator milestones and trust-program scrutiny rather than independent client-enforcement samples, misuse evidence or quantified prevention of future regression.

## Key numbers

- The operator reports correct CRL rollout finished at 18:31 UTC onApril17, 2020. (Description, timeline).
- Correct OCSP response rollout finished at 01:25 UTC onApril18, 2020, later than the CRL rollout. (Description, timeline).

## Methods and limits

Operator-authored incident with public questioning; live revocation data, presubmit code and mitigation artifacts not independently inspected. Reported completion does not establish every client's enforcement state.
