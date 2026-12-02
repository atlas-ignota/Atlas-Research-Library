---
type: "source"
kind: "webpage"
title: "[INFORMATIONAL] Upcoming change for Entrust CAs included in the Chrome Root Store"
author: ["Dickson, Ryan","Chrome Root Program"]
issued: "2024-06-27"
publisher: "CCADB Public"
link: "https://groups.google.com/a/ccadb.org/g/public/c/29CRLOPM6OM/m/-tvW5l-lAAAJ"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# [INFORMATIONAL] Upcoming change for Entrust CAs included in the Chrome Root Store

**Provenance.** Detailed Chrome decision and September 10 update in the same public thread. Read both plus the [companion Google blog](https://security.googleblog.com/2024/06/sustaining-digital-certificate-security.html) and [Q4 2024 retrospective](https://groups.google.com/a/chromium.org/g/security-dev/c/c8TwbxJVERk), posted 2025-02-27 by Jasika Bawa. The companion blog's ordinary helper extraction omitted its article; recovered body was checked.

**Who is behind it.** Dickson writes on behalf of the Chrome Root Program, which controls default trust in Chrome's root store. Findings are the browser's institutional assessment, not Entrust's admissions. The decision links individual Bugzilla examples but is not an independently coded incident census.

## Facts

- The June 27 action initially targeted earliest SCTs "after October 31, 2024 (GMT)" in Chrome 127+ (Upcoming change). Earlier certificates were to remain unaffected. Original decision, 2024-06-27. ^f1
- September 10 revised the start of blocking to "November 12, 2024" and Chrome 131+, using earliest SCTs after November 11 at 23:59:59 UTC (update). Original revised schedule, 2024-09-10; the SCT threshold and blocking date are different clocks. ^f2
- The later operational retrospective says distrust "went into effect on November 12th" (Q4 summary, Web PKI paragraph, 2025-02-27). Original Chrome retrospective confirming 2024-11-12 enforcement rather than merely a plan. ^f3
- Explicit local trust overrides the SCT constraints (June announcement): "the SCT-based constraints described above will be overridden". This is default-trust withdrawal, not global deletion of all possible trust paths. Original, 2024-06-27. ^f4

## Views

- Chrome cites "Untimely and often incomplete incident reporting", weak root-cause analysis, unmet commitments and failure to accept responsibility (reason list). It judges a six-plus-year pattern systemic and persistent, with revised proposals insufficient to establish measurable improvement. Browser findings, 2024-06-27; no quantified confidence. ^v1

## Summary

Chrome grounded its action in repeated behavior across incidents, including how Entrust explained, reported and remediated failures. Some linked violations were characterized as willful. Its assessment emphasized credible evidence of change over renewed promises similar to earlier commitments. This is a finding by the trust-granting institution; Entrust's positions belong in separate records.

Implementation used the independently recorded SCT time rather than simply relying on a certificate's claimed issuance date. Older certificates remained usable under the announced constraint, limiting immediate subscriber disruption. September's update aligned the action with Chrome 131 and moved the effective date. The later security-team retrospective confirms actual enforcement on November 12. Thus the June announcement, the original October cutoff, the revised November SCT cutoff and browser enforcement cannot be treated as one date.

## Key numbers

- Decision 2024-06-27; revised schedule 2024-09-10; final SCT cutoff 2024-11-11 23:59:59 UTC; enforcement 2024-11-12.
- From the March 6 public report in [[Entrust cPSuri incident - Outside discovery and delayed containment]]: 113 calendar days to this decision, 251 to enforcement (calculated; this is a chosen 2024 trigger, not first historical failure).

## Methods and limits

Primary browser judgment and implementation account. Linked examples are not a complete incident count. Enforcement concerns clients using the relevant Chrome root store; explicit trust overrides remain possible.
