---
type: source
kind: article
title: "Google Cloud (over)Run: How a free trial experiment ended with a $72,000 bill overnight"
author: ["Anderson, Tim"]
issued: 2020-12-10
publisher: "The Register"
link: "https://www.theregister.com/off-prem/2020/12/10/google-cloud-overrun-how-a-free-trial-experiment-ended-with-a-72000-bill-overnight/399601"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google Cloud (over)Run: How a free trial experiment ended with a $72,000 bill overnight

**Provenance.** Reporting based on Sudeep Chauhan's Milkie Way postmortem. The linked [original](https://blog.tomilkieway.com/72k-1/) failed DNS resolution during this run.

**Who is behind it.** Technology journalist quoting the affected founder; billing records were not independently inspected.

## Facts

- The account had a "$7.00 billing budget" but accrued a reported roughly $72,000 bill (opening). Incident in 2020; repeats Chauhan's account. ^f1
- Dashboard data reportedly took "more than 24 hours to update" (billing-controls discussion). Incident-era self-report, repeated by Anderson. ^f2
- Reported workload: "116 billion reads and 33 million writes" to Firestore (technical explanation). Incident-era founder claim; not a later independent measurement. ^f3
- Google waived the bill "as a one-time gesture" (closing). As of 2020-12-10; repeats founder's report. ^f4

## Views

- Chauhan argues that pricing and service interactions make inexpensive experimentation hazardous. ^v1

## Summary

A prototype moved from Cloud Functions to parallel Cloud Run requests; its Firebase project moved to paid usage. The rising displayed bill settled only after further updates. This demonstrates a reported alert-budget overrun, not a tested hard cap failing. The article does not establish a timestamp for the last resource operation.

## Methods and limits

Secondary reconstruction; elapsed billing updates must not be treated as continued execution after a verified stop.

## Full-text availability
Unavailable: plain "All rights reserved" and no reuse licence: footer says "Copyright. All rights reserved © 1998-2026."
