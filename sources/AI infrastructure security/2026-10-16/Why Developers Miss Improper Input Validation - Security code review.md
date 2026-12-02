---
type: "source"
kind: "paper"
title: "Why Don’t Developers Detect Improper Input Validation? '; DROP TABLE Papers; --"
author: ["Braz, Larissa", "Fregnan, Enrico", "Çalikli, Gül", "Bacchelli, Alberto"]
issued: "2021-05"
publisher: "2021 IEEE/ACM 43rd International Conference on Software Engineering (ICSE)"
link: "https://doi.org/10.1109/ICSE43902.2021.00054"
doi: "10.1109/icse43902.2021.00054"
arxiv: "2102.06251"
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

# Why Don’t Developers Detect Improper Input Validation? '; DROP TABLE Papers; --

**Provenance.** Primary planted-vulnerability experiment found through code-review citations. Read [arXiv author version](https://arxiv.org/pdf/2102.06251), especially methods and TablesII/IV, pp.3–8. Same work as conference DOI, not a separate note. DOI verified; byline restores Gül Çalikli's diacritics. Parallel reader checked table layout on individual pages, not raster images.

**Who is behind it.** Zurich software-engineering researchers, SNSF support. Convenience-recruited developers,105/146 reporting at least three professional years; not specifically professional security auditors.

## Facts

- One of two Java changes,137 or145 lines, was reviewed by each of146 developers; each contained one planted input-validation vulnerability plus a control corner-case bug: "137 lines of code" (§III-D, p.3). Vulnerable-change prevalence is100%; the reviewer did not initially receive an explicit vulnerability warning. Original 2021 experiment. ^f1
- First-pass findings were52/80 SQL-injection and14/66 quantity-validation targets (TableII, p.6): "Found" row. Derived misses are35% and78.8%, pooled80/146=54.8%. Prose says18% quantity detection, inconsistent with14/66=21.2%; use counts. Original 2021 results. ^f2
- After an explicit warning to reconsider,13 more SQLI and7 more quantity flaws were found, leaving60/146 misses (41.1%) (TableIV, p.8): "20 additional participants" (§IV-C). Final quantity misses are45/60=75% of remaining misses; conclusion's91% conflicts. Original 2021 results. ^f3
- Review duration was logged as a covariate, but no review-time mean/median is supplied in the inspected report: "Duration of the code review" (Table I). Released 146-row data differ from paper group/detection counts; no artifact time is paired with the paper's recall. Original report and current 2026-10-16 artifact check. ^f4

## Views

- Braz and colleagues argue that recognizable attack patterns and explicit security prompts improve detection. The prompted second pass also adds review time, so it cannot isolate warning effects from revisiting the code (§IV/Discussion). ^v1

## Summary

Detection is much better for a textbook SQL-injection pattern than a less stereotyped input flaw. An explicit positive warning recovers only one quarter of initial misses. The experiment is useful for task framing and vulnerability-type heterogeneity, while its100% vulnerable-change stream does not test base-rate effects. Internal percentage discrepancies and a mismatched public artifact prevent an exact joint detection/latency calibration.

## Key numbers

- First pass66/146 detect; warning adds20, leaving60/146 misses (TablesII/IV).
- Target prevalence100%; measured per-change latency summary not reported.

## Methods and limits

Isolated Java changes, convenience sample, no adaptive adversary and no no-warning second-pass control. [Replication record](https://doi.org/10.5281/zenodo.3996696) differs from the paper:78/68 rather than80/66 group sizes,64 rather than66 first detections. Calculation scripts and mismatch evidence are retained in this run's code-review dossier. Do not silently repair published percentages or merge unmatched timing and hit populations.
