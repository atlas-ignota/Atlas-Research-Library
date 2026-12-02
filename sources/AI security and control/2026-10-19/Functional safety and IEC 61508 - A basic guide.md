---
type: "source"
accessed: "2026-10-19"
areas: ["AI security and control"]
topics: ["Machinery stopping and functional safety standards"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Functional safety and IEC 61508: A basic guide"
author: ["International Electrotechnical Commission"]
issued: 2004
publisher: "IEC"
link: "https://www.ida.liu.se/~simna73/teaching/SCRTS/IEC61508_Guide.pdf"
license: "IEC 2004: free reproduction except advertising, endorsement or commercial purposes; source acknowledgement required"
tier: 1
---

# Functional safety and IEC 61508: A basic guide

**Provenance.** Complete May 2004 IEC guide read from a university-hosted copy. Earlier November 2002 edition surfaced but was not substituted. This predates the 2010 standard revision.

**Who is behind it.** IEC, the issuing standards organization; an introductory explanation, not a certification report. No named individual author or funding declaration.

## Facts

- Functional-safety specification has separate function and integrity requirements: "what the function does" versus "the likelihood of a safety function being performed satisfactorily" (§2.2, p.4). As of 2004; original IEC explanation. ^f1
- Its illustrative blade requirement combines cover displacement, response and integrity: "stopped within 1 second" and "SIL2" when the cover opens at least 5 mm (§3.5, p.8). As of 2004; hypothetical specification, not measured performance. ^f2
- The safety-related system includes the complete sensor/logic/communications/final-actuator path and critical human actions (§3.2, p.7): "all parts of the system". As of 2004; original explanation. ^f3
- SIL 1–4 are progressively stricter integrity levels; functions without sufficient implementation independence inherit the highest relevant SIL (§3.4, p.8): "sufficient independence of implementation". As of 2004; explanation of that edition. ^f4

## Views

- IEC presents lifecycle engineering, prevention of systematic faults and control of random failures as complementary; complexity prevents exhaustive behavioral testing (§§2.4, 3.3, pp.5,7–8). No numerical confidence estimate. ^v1

## Summary

The guide shows how a stop specification combines a physically defined safe behavior, a time bound and an integrity target derived from risk. A fast test result alone does not establish the integrity target. Its rotating-blade example specifies stopping after an interlocked cover opens, then allocates SIL2; this is a teaching example rather than a general emergency-stop prescription.

The framework covers conception, risk analysis, specification, design, commissioning, validation, operation, maintenance, modification and disposal. It includes both hardware and software and both random and systematic failures. Assessment and documentation sit alongside technical development in the requirements map (p.10). The guide offers a useful conceptual bridge, while the current edition and machinery-specific numerical requirements need later sources.

## Key numbers

- Four SILs (§3.4, p.8); illustrative 5 mm / 1 second / SIL2 requirement (§3.5, p.8), matching ^f2–f4.

## Methods and limits

Explanatory guide to the earlier standard; no field dataset, detailed numerical SIL table or empirical stop-failure estimate. No claim that 2004 security exclusions describe the current standard.

