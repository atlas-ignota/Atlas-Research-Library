---
type: source
kind: post
title: "SharePoint Under Siege: ToolShell Exploit (CVE-2025-49706 & CVE-2025-49704)"
author: ["Eye Security"]
issued: 2025-07-19
publisher: "Eye Research"
link: "https://research.eye.security/sharepoint-under-siege/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SharePoint Under Siege: ToolShell Exploit (CVE-2025-49706 & CVE-2025-49704)

**Provenance.** Original responder account, found through ToolShell searches. Read the live article, including its July 29 correction and remediation sections; this is the corrected edition, not a reconstruction of the July 19 text.

**Who is behind it.** A commercial incident-response and monitoring provider reporting its own telemetry and internet scan. Its customer visibility and detection artifacts constrain coverage; incident publicity also markets its services.

## Facts
- Eye reports scanning over 23,000 servers and finding "more then 400 systems actively compromised" (opening). As of the updated July 2025 account; original measurement, counting systems rather than organizations. ^f1
- The July 29 correction describes its July 18 observations as "not a true zero-day" (§Clarifications and Corrections). It attributes observed July 17–19 activity to CVE-2025-49706/49704, rather than the later bypass identifiers. Original correction, based partly on researcher feedback. ^f2

## Views
- Eye recommends key rotation and compromise assessment: "Patching alone is not enough." (§What to do now; July 2025). Reason: stolen machine keys preserve access. No confidence interval or complete victim census is supplied. ^v1

## Summary
The corrected account distinguishes observed exploitation of unpatched systems from separately identified bypass variants. Its scan establishes detected compromises in a selected internet-visible population. It does not show that every detected victim had installed the July update, or that the later bypass caused those compromises.

## Key numbers
- Over 23,000 scanned servers; over 400 detected compromised systems (opening, f1). These are not a measured global attack rate.

## Methods and limits
Original telemetry plus scanning; findings changed during response. Compare [[ToolShell - Kaspersky patch analysis July 2025]] for a laboratory bypass demonstration and [[CISA SharePoint exploitation alert - corrected August 2025]] for government CVE corrections. These evidence types answer different questions.
