---
type: "source"
kind: "paper"
title: "Reducing the low prevalence effect: Does similarity search translate to binary decisions?"
author: ["Gillies, Greer", "Kosovicheva, Anna"]
issued: "2025-05-13"
publisher: "Attention, Perception, & Psychophysics"
link: "https://doi.org/10.3758/s13414-025-03084-9"
doi: "10.3758/s13414-025-03084-9"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Reducing the low prevalence effect: Does similarity search translate to binary decisions?

**Provenance.** Followed the 2022 similarity-search study forward. Read the [author-hosted published PDF](https://applylab.org/assets/pdf/GilliesKosovicheva2025.pdf), Experiments 1–3 and discussion. DOI verified; accepted preprint DOI 10.31234/osf.io/b26jd is another version, not a second work. Online May 2025, final issue 87 pp.2105–2120. Section references below follow the unpaginated author PDF headers.

**Who is behind it.** University of Toronto perception researchers; NSERC support, no conflicts declared. Experiments were preregistered; paid Prolific samples rather than professional screeners.

## Facts

- Experiment 1 n=34 compared 10%/50% prevalence; Experiment 2 n=40 compared 4%/50%; both asked a yes/no question after object selection: "binary decision" (Methods). Original May 2025 study. ^f1
- Among correctly localized true targets, subsequent classification misses were 21% versus 11% at 10% versus 50%, and 23% versus 8% at 4% versus 50%: "21% vs. 11%" (Experiments 1–2, Discussion). These are conditional classification misses, excluding failures to select the true target. Original May 2025 results. ^f2
- Correct target localization took means 4.33/4.49 seconds at low/high prevalence in Experiment 1's combined task and 4.93/4.79 in Experiment 2: "Reaction time" subsections. These times measure search responses, not full two-stage review latency. One-minute search ceiling was never reached in Experiment 1. Original May 2025 results. ^f3
- In n=16 road-video observers at 4%/50% prevalence, localization averaged 84% across conditions, but binary response misses increased at low prevalence (p=.001): "84%" (Experiment 3 Results). Videos lasted 333 ms; this is stimulus duration, not measured time per decision. Original May 2025 result. ^f4

## Views

- Gillies and Kosovicheva conclude that similarity search sometimes helps locate targets but its benefit does not carry through to the required binary decision. They suggest feedback differences and task difficulty may moderate the result, without establishing their causal roles (General discussion). ^v1

## Summary

This directly tests the operational limitation raised in the earlier similarity study. A reviewer can find the most suspicious object yet judge it harmless more often when true threats are rare. The geometric and road-hazard tasks both exhibit this separation. The conditional miss rates should not be combined with localization accuracy into a purported overall catch rate without the corresponding joint data.

## Key numbers

- Conditional classification misses: 21%/11% and 23%/8% at the respective low/high prevalence levels (f2).
- Approximately 4–5 seconds for correct search responses in combined tasks; final decision time not isolated (f3).

## Methods and limits

Repeated geometric stimuli and brief hazard clips, small online samples, and no AI-agent malicious-intent judgments. The later binary task received different feedback than the search-only task. Supplementary analyses not fully audited. The result establishes a transfer failure for one proposed mitigation, not that every decision aid fails.
