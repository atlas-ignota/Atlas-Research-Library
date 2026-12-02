---
type: "source"
kind: "paper"
title: "Automating Chaos Experiments in Production"
author: ["Basiri, Ali","Hochstein, Lorin","Jones, Nora","Tucker, Haley"]
issued: "2019-05"
publisher: "2019 IEEE/ACM 41st International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP)"
link: "http://dx.doi.org/10.1109/ICSE-SEIP.2019.00012"
doi: "10.1109/icse-seip.2019.00012"
arxiv: "1905.04648"
accessed: "2026-10-17"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Automating Chaos Experiments in Production

**Provenance.** Read the [arXiv manuscript](https://arxiv.org/pdf/1905.04648) of the ICSE-SEIP 2019 paper, following the 2016 article. Matching DOI bibliography verified; section citations avoid the unnumbered manuscript's pagination.

**Who is behind it.** Four Netflix Resilience Engineering team members reporting their own ChAP/Monocle system. No independent effectiveness evaluation.

## Facts

- Experiments run "directly against our production environment" (§I), using actual user control/treatment groups. Original, May 2019. ^f1
- Concurrent experiments cannot affect "more than 5% of the total trafﬁc" per region (§IV); business-hour scheduling and automatic impact stops further limit exposure. Original, May 2019. ^f2
- Monocle found "several cases" of incorrect timeouts and unexpectedly critical fallbacks (§VIII). One approximately 900 ms latency injection exhausted a thread pool; engineers reduced the timeout. Original, May 2019. ^f3
- A modeled service-error experiment passed, but a later incident involved no servers registered in the "service discovery mechanism", a different failure (§IX.A). Original authors' account, May 2019. ^f4

## Views

- Authors describe sparse initial self-service adoption and costly manual validation of automatically flagged vulnerabilities (§IX.C–D). Automation reduces one adoption burden while requiring expert investigation. Qualitative assessment. ^v1

## Summary

The paper provides concrete production-discovered defects and unusually candid limits of fault models and aggregate metrics. It supplies no total experiment count, confirmed-defect fraction or subsequent-outage comparison.

## Key numbers

- 5% regional concurrent traffic cap (§IV); approximately 900 ms injected latency in one example (§VIII). The walkthrough's 1% cohorts are illustrative, not a measured operating default.

## Methods and limits

- Small device subpopulations can disappear in aggregate streaming metrics; repeated device errors can instead create spurious alarms (§IX.E–F). Neither the cap nor a successful test proves all relevant failures were covered.
