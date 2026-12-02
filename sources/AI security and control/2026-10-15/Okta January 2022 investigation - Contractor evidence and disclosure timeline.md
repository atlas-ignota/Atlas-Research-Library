---
type: source
kind: post
title: "Okta’s Investigation of the January 2022 Compromise"
author: ["Bradbury, David"]
issued: 2022-03-24
publisher: "Okta"
link: "https://www.okta.com/en-gb/blog/company-and-culture/oktas-investigation-of-the-january-2022-compromise/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Okta’s Investigation of the January 2022 Compromise

**Provenance.** Read the operator's timeline and scoping explanation through the helper. Current regional page and datePublished metadata date it March 24; contemporary coverage places the account March 23. Retained the inspected page's date rather than silently resolving this discrepancy. Earlier dated URL and regional copies are the same work.

**Who is behind it.** Okta's CSO, explaining delayed access to Sitel's commissioned forensic report. The report itself and raw logs were not published here.

## Facts

- Sitel received a report dated March 10; Okta received a summary March 17 and the full report March 22 at 12:27 UTC (Timeline). The operator says the screenshots were "not contained in the Sitel summary report" (after Timeline). Original chronology in the inspected March 24, 2022 edition. ^f1
- LAPSUS$ posted screenshots March 22 at 03:30 UTC; Okta connected them to January at 05:00 (Timeline: "Screenshots shared online by LAPSUS$"). Original operator record of attacker-held evidence reaching the public, in the inspected March 24, 2022 edition. ^f2
- Review of more than 125,000 entries produced a "maximum potential impact" of 366 tenants accessed by any Sitel employee during the five-day window (scoping paragraph). Original estimate, not 366 attacker-confirmed intrusions. ^f3

## Views

- Bradbury acknowledges that Okta should have acted faster on the summary (after Timeline); no quantified confidence. ^v1

## Summary

Evidence was divided among the contractor, its forensic firm, Okta and the attacker. The public screenshots triggered renewed attention; the timeline does not prove that they were the sole cause of report delivery. Twelve calendar days separate the report's date and Okta's receipt of the full version, versus five after receipt of the summary. The potential-impact denominator deliberately included legitimate activity by all Sitel support workers. The later two-tenant finding therefore narrows a conservative exposure set rather than disproving 366 confirmed compromises.

## Key numbers

- March 10→22: 12 days; March 17→22: five days. Over 125,000 entries; 366 potentially impacted tenants (^f1–^f3).

## Methods and limits

Company reconstruction; no independent custody verification. Distinguish evidence availability, disclosure and investigation completion. Final account: [[Okta January 2022 final investigation - Narrowing from 366 to two tenants]].
