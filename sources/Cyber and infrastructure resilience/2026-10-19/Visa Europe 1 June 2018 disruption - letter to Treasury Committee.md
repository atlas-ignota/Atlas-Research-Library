---
type: "source"
kind: "testimony"
title: "Letter from Visa regarding service disruption, 15 June 2018"
author: ["Hogg, Charlotte"]
issued: "2018-06-15"
publisher: "Visa Europe; published by UK Parliament Treasury Committee"
link: "https://www.parliament.uk/globalassets/documents/commons-committees/treasury/correspondence/2017-19/visa-response-150618.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "Open Parliament Licence v3.0 (publisher site terms)"
---

# Letter from Visa regarding service disruption, 15 June 2018

**Provenance.** Original letter, read in Parliament's browser PDF; helper downloads returned HTTP 403. Legacy /documents/ and /globalassets/ routes are versions of this same work. Parliament published it on 19 June. Note is compressed to respect the browser's reproduction limit.

**Who is behind it.** Visa Europe CEO Charlotte Hogg; operator self-report under parliamentary scrutiny.

## Facts

- Original incident window: "14:35 British Summer Time" on 1 June to 00:45 on 2 June 2018 (p. 1): 10h10m calculated. ^f1
- Recovery milestones: "19:10" faulty-system deactivation; "20:15" impact largely resolved; "00:45" normal service at both centres (p. 2). As of the incident; original operator account. ^f2
- "5.2 million (10%)" of 51.2 million European-system transaction attempts failed (p. 4); "2.4 million (9%)" of 27.6 million UK-issued-card attempts failed (p. 5). Incident-window operator counts; retries roughly halve the failure rate. ^f3
- Cause: "very rare partial failure" of a switch component prevented backup activation and congested the second site through synchronisation (p. 2). As of 15 June, precise physical failure explanation remained under investigation (p. 5). ^f4

## Views

- Hogg proposes automatic isolation, response changes, VisaNet migration and EY review (pp. 8-9). ^v1

## Summary

Partial failure persisted despite redundant sites. Ordinary processing recovery exceeded two hours; this timing comparison does not determine PFMI compliance or applicability. This was a hardware incident. Later review recommendations are recorded separately in the PSR direction note.

## Key numbers

- Full window 10h10m; UK failed attempts 2.4m/27.6m, European-system failed attempts 5.2m/51.2m (pp. 1, 4-5).

## Methods and limits

Operator counts measure attempts, including retries, rather than distinct lost purchases. At the original reading the helper was blocked; the dated recovery below records the local copy and its conversion limits.
