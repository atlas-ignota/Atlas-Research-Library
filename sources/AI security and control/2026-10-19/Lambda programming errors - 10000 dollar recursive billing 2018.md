---
type: source
kind: post
title: "Lambda programming errors that could cost you thousands of dollars a day!"
author: ["Perera, Asankha"]
issued: 2018-05-19
publisher: "Medium"
link: "https://asankha.medium.com/lambda-programming-errors-that-could-cost-you-thousands-of-dollars-a-day-265dfac354f"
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

# Lambda programming errors that could cost you thousands of dollars a day!

**Provenance.** Read the original founder's post through web retrieval; both fetch-source URL variants returned HTTP 403.

**Who is behind it.** SLAppForge founder describing his team's incident, without public billing logs or an independent review.

## Facts

- Perera reports a "bill close to $10K" within a week (opening). As of 2018-05-19; original self-report. ^f1
- AWS staff raised the >$7,500 month-to-date bill on "17th of May" (opening). Original discovery milestone, distinct from final cost. ^f2
- Disabling triggers left charges and executions recurring the next day (Still getting charged!). Quote: "executing again". Original; queued-event replay was their hypothesis. ^f3
- Setting the "concurrent execution limit to zero" on all functions eventually appeared to stop billing (Disabling the Lambdas). Original; no timed cessation proof. ^f4

## Views

- Perera requests a hard account spending limit; the post does not establish a configured budget alert that malfunctioned. ^v1

## Summary

An overbroad CloudTrail/S3 configuration created an event loop invoking Lambda. Discovery came through a staff call. Trigger removal and concurrency-zeroing were different interventions.

## Methods and limits

Incident-era account; current AWS controls differ.
