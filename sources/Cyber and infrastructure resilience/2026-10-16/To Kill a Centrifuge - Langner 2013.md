---
type: source
kind: report
title: "To Kill a Centrifuge: A Technical Analysis of What Stuxnet’s Creators Tried to Achieve"
author: ["Langner, Ralph"]
issued: 2013
publisher: "The Langner Group"
link: "https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# To Kill a Centrifuge: A Technical Analysis of What Stuxnet’s Creators Tried to Achieve

**Provenance.** November 2013 report read at [Yale faculty mirror](https://cs.yale.edu/homes/jf/Langner.pdf), particularly pp. 3–10/15–17. Publisher URL identified as another copy; path date is not publication date.

**Who is behind it.** Industrial-control security researcher and commercial consultant; combines malware analysis with plant-engineering reconstruction. Strategic-intent narrative is interpretation.

## Facts

- Older Stuxnet payload supplants legitimate Cascade Protection System output control (pp. 8–10): "actuator) manipulations of legitimate control logic no longer have any effect" (p. 9). Original reverse-engineering claim,2013; not a verified count of defeated plant safeguards. ^f1

## Views

- Langner argues for intended chronic degradation, while stating "The actual outcome at Ground Zero is unclear" (p. 4). Claimed operational outcome and strategic motive remain uncertain. ^v1

## Summary

The report describes an early Stuxnet payload aimed at a centrifuge-cascade protection function, distinct from its better-known speed manipulation. It gives a predecessor to safety-targeting malware, while lacking direct on-site outcome validation. Specific pressure/calibration mechanisms partly depend on engineering inference.

## Methods and limits

Code, imagery and process reconstruction; not a certified Triconex-style SIS case or a controlled attack experiment. No AI attribution.
