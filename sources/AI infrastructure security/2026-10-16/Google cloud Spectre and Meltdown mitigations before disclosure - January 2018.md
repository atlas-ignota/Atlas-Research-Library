---
type: "source"
kind: "post"
title: "Protecting our Google Cloud customers from new vulnerabilities without impacting performance"
author: ["Sloss, Ben Treynor"]
issued: "2018-01-11"
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/topics/inside-google-cloud/protecting-our-google-cloud-customers-new-vulnerabilities-without-impacting-performance"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Protecting our Google Cloud customers from new vulnerabilities without impacting performance

**Provenance.** Original Google deployment account, read in full via fetch-source; followed its January 3 and January 5 background posts.

**Who is behind it.** Google's VP, 24x7 reports on his employer's infrastructure. Original operator account with marketing incentives; no independent fleet audit.

## Facts
- Google began production mitigations for variants 1 and 3 in September 2017: "In September, we began deploying solutions" (middle, rollout chronology). As of January 11, 2018; original account. Refined versions followed in October. ^f1
- Before January disclosure, "By December, all Google Cloud Platform (GCP) services had protections in place" (Retpoline rollout). Same date; original claim covering all then-known variants. It supplies no server count. ^f2
- The rollout used live migration and reports "no customer support tickets" related to the updates (same section). Same date; original operational observation, not independent performance measurement. ^f3

## Views
- Sloss favors Retpoline for variant 2 on contemporary hardware and says unusual complexity justified an exception to Project Zero's normal disclosure deadline. No quantified uncertainty. ^v1

## Summary
Months of restricted coordination supported engineering, testing, compiler changes and production rollout. This is actual deployed protection, with a named service boundary and pre-disclosure completion month. It is not a census of protected computers worldwide.

## Key numbers
- September start, October refinement, December completion claim (f1–f2).

## Methods and limits
Self-report. January 5's [companion explanation](https://blog.google/products/google-cloud/answering-your-questions-about-meltdown-and-spectre/) says customers managing guest operating systems still needed their own updates. Service/hypervisor protection must not be equated with every guest process being protected.
