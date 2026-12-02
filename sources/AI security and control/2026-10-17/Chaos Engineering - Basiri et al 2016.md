---
type: "source"
kind: "paper"
title: "Chaos Engineering"
author: ["Basiri, Ali","Behnam, Niosha","de Rooij, Ruud","Hochstein, Lorin","Kosewski, Luke","Reynolds, Justin","Rosenthal, Casey"]
issued: "2016-05"
publisher: "IEEE Software"
link: "http://dx.doi.org/10.1109/MS.2016.60"
doi: "10.1109/ms.2016.60"
arxiv: "1702.05843"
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

# Chaos Engineering

**Provenance.** Read the [author manuscript](https://arxiv.org/pdf/1702.05843), posted February 2017, of the 2016 IEEE Software article (33(3), pp. 35–41). DOI helper verified matching title and authors. Page references below use the manuscript's numbered pages, not journal pagination.

**Who is behind it.** Netflix Traffic and Chaos Team engineers describing their own practices and advocating the discipline. No independent effectiveness study.

## Facts

- Chaos Monkey selects production virtual machines and "terminates them" during working hours (Introduction, manuscript p. 1). Original programme description, as of 2016. ^f1
- Regional exercises redirect real client requests: "we do not actually take an entire Amazon region offline" (Vary real-world events, p. 7). Production traffic changes are real; the regional infrastructure failure is simulated. Original, as of 2016. ^f2
- Reported cadence: Monkey on weekdays and Kong "once a month" (Automate experiments, p. 8). Original, as of 2016; not a verified 2026 schedule. ^f3

## Views

- Authors recommend steady-state hypotheses, realistic disturbances, production experiments and repeated automation. They argue system changes make previous experimental confidence decay (pp. 4–8); no numerical decay rate. ^v1

## Summary

The article formalizes an engineering approach and explains customer-boundary measures such as stream starts, controls, fallbacks and limited user cohorts. Its bookmark experiment is explicitly hypothetical. It is useful for experiment design and classifying production tests, but supplies neither an exercise failure-rate denominator nor measured later outage reduction. Its claim that Monkey changed engineers' design habits is operator testimony.

## Key numbers

- Weekday Monkey / monthly Kong cadence (p. 8); no outcome sample size.

## Methods and limits

- Practitioner account, not a comparative trial. The 92% catastrophic-failure statistic on p. 6 repeats Yuan et al.'s separate failure study; it is not a Netflix rehearsal success rate and was not independently read in this run.
