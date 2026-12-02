---
type: "source"
kind: "webpage"
title: "PhotoDNA FAQ"
author: ["Microsoft"]
publisher: "Microsoft"
link: "https://www.microsoft.com/en-us/PhotoDNA/FAQ"
accessed: 2026-10-18
tier: 2
areas: ["AI infrastructure security"]
topics: ["Client-side content scanning and safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PhotoDNA FAQ

**Provenance.** Read Microsoft's original FAQ, especially original/on-premise comparison, cloud API, image retention, eligibility and NCMEC reporting. No publication date is shown; accessed October 18, 2026. Companion product page was read by a delegated reader; this note keeps the more specific FAQ as the evidence source.

**Who is behind it.** Product operator Microsoft, marketing and documenting its own service. Privacy/security assertions are vendor claims, not independent cryptographic or operational error-rate tests.

## Facts

- Earlier PhotoDNA required integration into "on premise solutions"; the cloud offering is reached through a REST API (first question; content-hosting question). As of access; original operator documentation. On-premise matching and the hosted API have different raw-image access boundaries. ^f1
- The FAQ asks about images sent to Microsoft and says the service "does not store customer images at any time" (retention/illegal-material questions). As of access; original retention claim. Images reach the service before hashing; lack of retention is not local-only computation. ^f2
- Access is vetted on a "case-by-case basis" and the cloud service is restricted to child-exploitation matching. Microsoft may audit use and send NCMEC aggregate match counts; the customer still has its own reporting obligations (eligibility; Can Microsoft report matches). As of access; original service rules, no universal false-match or confirmed-case count. ^f3

## Views

- Microsoft presents a nonreversible hash as protecting image content (retention question); this claim is narrower than proof that sharing hashes leaks no information or that the hosted service never sees images. ^v1

## Summary

PhotoDNA is a production known-image matching technology, with both on-premise integration and a hosted service. The FAQ's cloud data flow rules out calling every PhotoDNA deployment raw-data-local. Qualified platforms can compare media against known abusive imagery, then investigate/report under their own duties. The FAQ gives no time-bounded detection total or rate of erroneous user reports. [[PhotoDNA false-alarm claim - Farid congressional testimony 2019]] records the developer's published numerical claim separately.

## Key numbers

- No measured operational false-match rate or verified criminal-case count here.

## Methods and limits

Undated operator documentation; approvals, matching, reporting and legal confirmation are separate endpoints. This FAQ does not enumerate the full deployed customer population.
