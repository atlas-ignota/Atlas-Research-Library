---
type: "source"
kind: "report"
title: "In a World First, Yokogawa’s Autonomous Control AI Is Officially Adopted for Use at an ENEOS Materials Chemical Plant"
author: ["ENEOS Materials Corporation","Yokogawa Electric Corporation"]
issued: "2023-03-30"
publisher: "Yokogawa Electric Corporation"
link: "https://www.yokogawa.com/news/press-releases/2023/2023-03-30/"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Formal adoption of FKDPP at ENEOS Materials

**Provenance.** Complete announcement text read on the vendor's official site. Continuation of the JSR trial; ENEOS Materials inherited the former elastomers business. The [Japanese release](https://www.yokogawa.co.jp/news/press-releases/2023/2023-03-30-ja/) and regional copies are versions.

**Who is behind it.** Joint operator/vendor account, with a quote from NAIST's algorithm co-developer. The first-adoption claim relies on commissioned IoT Analytics research, not a published comparative audit.

## Facts
- Initial control ran "from January 17 to February 21, 2022" (trial chronology): 35 days/840 hours. Original account as of 2023-03-30. ^f1
- After scheduled maintenance the trial resumed, lasting "almost an entire year" before formal adoption (opening). Same date; original report. This is not a claim of uninterrupted operation since January 2022. ^f2
- During the reported year, "No problems were observed" (Year-round stability). Same date; participants' incident claim, without logs or incident definitions. ^f3
- Manual inputs were eliminated, and the same model remained usable after subsequent maintenance modifications (Lightened workload; Robustness). Same date; original operational claims; quote anchoring the latter: "same AI control model". ^f4

## Views
- NAIST's Takamitsu Matsubara attributes robustness to process knowledge encoded in the reward function; ENEOS plans further applications. No probability of unsafe behavior is estimated. ^v1

## Summary
The operator formally adopted FKDPP for distillation control after testing across seasons. The source reports stable quality and a 40% reduction in steam consumption and associated CO₂ relative to manual control (Reduced environmental impact), without supplying the baseline dataset.

## Key numbers
- 35 days/840 hours initially; nearly one year subsequently; 40% steam/CO₂ reduction (chronology; environmental-impact section).

## Methods and limits
Self-reported deployment results. No independent cybersecurity test, safety-envelope specification, override timing or failure log.
