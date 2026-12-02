---
type: "source"
kind: "report"
title: "Why Industry Needs Time: A Power Industry Case Study"
author: ["Martin, Aaron"]
issued: "2016"
publisher: "Bonneville Power Administration / NIST workshop"
link: "https://www.nist.gov/system/files/documents/2016/11/02/02_martin_timing_needs_for_power_industry_final.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Why Industry Needs Time: A Power Industry Case Study

**Provenance.** Read the presentation cover and slides 25–27 on the outage and remedies, with surrounding timing-use material skimmed. NIST's October 2016 workshop trail establishes context. The cited March 15, 2014 date is the start of satellite testing, not a verified date for BPA's outage.

**Who is behind it.** A Bonneville Power Administration engineer reporting the federal transmission operator's experience. Original operator presentation; it does not provide a public event report, oscillography package or station-level engineering record.

## Facts

- Slide 25 describes a "500kV transmission line outage" caused by bad GNSS data and line-current differential response during GPS testing. As of the 2016 presentation; original operator account of a field protection misoperation, not malicious spoofing or jamming. ^f1
- Its reproduced official notice says SVN64 was undergoing checkout from March 15, 2014 and broadcast data identifying it as "unusable for navigation" (slide 25). As of the cited notice; repeats the GPS program notice rather than establishing the outage date. [Historical notice URL](https://www.gps.gov/news/2014/05/GPS-device-problem/) is cited in the slides; original notice not independently recovered here. ^f2
- Remedies include tracking tests, receivers recognizing test mode, in-channel timing, changing differential sensitivity and using "zero and negative sequence" elements (slide 27). As of 2016; operator-listed resolutions, with no per-line completion ledger or quantified holdover. ^f3

## Views

- Martin presents timing and source-validation errors as operational protection hazards and in-channel timing as a source/backup option (slides 25–27). The slides do not evaluate alternative-clock endurance. ^v1

## Summary

This operator account is stronger than a hypothetical attack for establishing that bad satellite-derived time can reach line protection and interrupt transmission service. The indicated mechanism is a line-current differential response to GPS test data accepted by some receivers. It is distinct from January 2016's small UTC-offset error and from an adversarial transmitter.

The original slides establish a 500 kV outage but do not give the two-line count and lengths quoted in later NASPI reporting. Those additional particulars should remain explicitly secondary. Likewise, the satellite checkout's start date cannot be used as the exact outage date.

The resolutions emphasize both input validation and reducing dependence on the input: recognize test-mode data, monitor test notices, use the protection channel for timing, and change the relevant differential elements/settings. Their mention establishes that BPA considered/applied these responses, but does not quantify coverage or prove every scheme was retrofitted.

## Key numbers

- 500 kV line outage (slide 25); March 15, 2014 is the cited start of SVN64 checkout, not a verified outage timestamp.

## Methods and limits

Selected primary workshop slides. No load-loss amount, outage duration, exact protection configuration or public post-remedy acceptance results. Text/captions are retained in the linked full text; diagrams are omitted.
