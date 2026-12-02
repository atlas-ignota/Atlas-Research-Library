---
type: "source"
kind: "report"
title: "System Design and Analysis"
author: ["Federal Aviation Administration"]
issued: "2024-08-30"
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25.1309-1B.pdf"
report-number: "AC 25.1309-1B"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# System Design and Analysis — FAA AC 25.1309-1B

## Provenance
Read the current FAA advisory circular's single-failure, common-cause and assumption-validation sections; delegated reader checked the FAA listing as Active and superseding 1A. Found through aircraft dissimilar-software searches. System Design and Analysis - FAA AC 25.1309-1B - Full text

## Who is behind it
FAA Aircraft Certification Service, AIR-600; signed by Daniel J. Elgas. Provides an acceptable means, among alternatives, of showing compliance with transport-aircraft equipment/systems requirements. It is certification guidance rather than an empirical study of independent implementations.

## Facts
- FAA states: “A single failure includes any set of failures that cannot be shown to be independent from each other.” (§7.3.1, p.7-1). As of 2024-08-30; original guidance for assessing the single-failure criterion. ^f1
- Common-cause assessment explicitly covers a system and “an associated safeguard” as well as redundant channels (§7.4, pp.7-2–7-3). As of 2024-08-30; original guidance, directly applicable in form to command/monitor or system/protection architectures. ^f2
- The “Common Mode Analysis” checks independence assumptions against specification, design, implementation, manufacturing, maintenance and environmental causes (Appendix B, B.1.6.3, p.B-3). Original guidance as of 2024-08-30; no coding-team independence exemption. ^f3

## Views
- FAA calls for justified and validated assumptions, with conservatism or sensitivity analysis when validity cannot be established (§7.9, p.7-8). The reasoning is that unsupported independence can hide a single effective cause spanning multiple defenses. No universal software failure probability is supplied. ^v1

## Summary
The circular explains how fail-safe design and system safety analysis support compliance with 14 CFR 25.1309. A hazardous or catastrophic outcome is assessed at the aircraft level; channel counts alone do not establish an acceptable architecture. The single-failure criterion treats multiple failures as one when their independence cannot be shown.

The common-cause analysis includes shared requirements, implementation and operational processes. It also covers the pair formed by a system and its safeguard, making it relevant to model-based monitoring even when the two channels perform different tasks. Their power, data paths, environment or underlying assumptions can still defeat both.

The guidance does not generically require different software suppliers or assign a reliability credit to using them. Dissimilarity is a possible engineering defense whose contribution must fit the overall safety assessment. The particular assurance objectives for airborne software sit in other guidance, including the already catalogued AC 20-115D and its recognized DO-178C framework.

## Key numbers
- AC 25.1309-1B, issued 2024-08-30. No measured joint-failure rate or generic dissimilar-software credit.

## Methods and limits
- Outcome-based certification analysis, not proof that all certified implementations fail independently. Applicability is transport-category aircraft under the cited rule.

## 2026-10-16 — codex-2 — gpt-6: numerical targets and observed-rate comparisons

**Provenance.** Read Appendix A, pp. A-1–A-2, in the already archived circular. This adds the source's interpretation/history of its numbers; existing topics and earlier content retained.

### Facts
- FAA's historical allocation moves from roughly 10^-6 severe accidents/flight-hour to 10^-7 systems-related catastrophic conditions/hour, then divides by an assumed 100 conditions to obtain 10^-9 per individual condition/hour (Appendix A.1–A.2, p. A-1; "one hundred catastrophic failure conditions"). Original 2024 account of historical guidance; no new observed fleet result. ^f20261016-c2-1
- FAA expressly states: "The quantitative values in this AC do not represent FAA accident-rate goals or expectations." (Appendix A.6, p. A-2). Guidance applies within the prescribed analysis to statistically controllable contributors; meeting 10^-9 alone is insufficient if experience shows the failure can occur. Original guidance as of 2024-08-30. ^f20261016-c2-2

### Views
- FAA regards the combined qualitative/fail-safe/quantitative approach as acceptably demonstrated in service (Appendix A.6), but supplies no matched forecast/outcome calibration dataset in this appendix. ^v20261016-c2-1

### Comparison limits
[[US Civil Aviation Accident Statistics 2005-2024 - Part 121 Table 5]] supplies all-cause fatal accidents and actual flight-hour/departure exposure; those outcomes are not each individual system-condition probability. [[Auxiliary Power Unit Battery Fire - NTSB AIR-14-01]] gives a closer estimate/outcome comparison for the same cell-venting phenomenon. A numerical target, a system estimate and a measured all-cause rate are different evidence types.
