---
type: "source"
kind: "paper"
title: "Effects of blinded and nonblinded sequential human redundancy on inspection effort and inspection outcome in low prevalence visual search"
author: ["Cymek, Dietlind Helene"]
issued: "2024-10-03"
publisher: "Scientific Reports"
link: "http://dx.doi.org/10.1038/s41598-024-72210-8"
doi: "10.1038/s41598-024-72210-8"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0"
oa-url: "https://www.nature.com/articles/s41598-024-72210-8.pdf"
imported-from: "dot escher 2026-10-16/Effects of blinded and nonblinded sequential human redundancy on inspection effort and outcome.md"
---

# Effects of blinded and nonblinded sequential human redundancy on inspection effort and inspection outcome in low prevalence visual search

## Provenance

Escher draft checked against the original publisher-deposited article recovered as Europe PMC XML after Nature/PMC downloader challenges. Methods, results and discussion read; no replication.

## Who is behind it

Dietlind Helene Cymek, Department of Psychology and Ergonomics, Technische Universität Berlin. No competing interests declared; open-access funding organized by Projekt DEAL. Participants were nonexperts and not exclusively students.

## Facts

- Analyzed samples "consisted of 60 participants" and "consisted of 57 participants" (respective Methods/Participants sections). Original 2024 experiments. Each used 320 images, including 32 target-containing images and 36 target letters (Procedure). ^f1

- Blinded teams found "6.38 defects on average (70,88%)" versus solo inspectors' "3.58 defects (39,78%)" per block (Experiment 1 Discussion). Original 2024 laboratory results; decimal commas retained in quotations. Arithmetic miss complements are 29.12% and 60.22%, calculated here. ^f2

- Team labor was 15.31 versus solo 7.95 seconds/image (Experiment 1 Results/Inspection time); Methods defines team time as "the sum of both individual inspection times". Original 2024 result. Winsorized false-alarm means were 3.00 versus 1.60 over 320 images (False alarms); these are counts, not rates per target. ^f3

## Views

- Cymek concludes that sequential redundancy improves detection but remains far from complete. Nonblinded predecessor information changes behavior, with reduced second-inspector effort relative to first inspectors; the comparison with solo inspectors was not significant. ^v1

## Summary

Two laboratory studies test duplicate inspection in low-prevalence visual search. Participants sharpened noisy images with a mouse to find target E letters among distractor F letters. The blinded design combines separate inspections. It raised target detection from 39.78% to 70.88%, while increasing combined labor and false alarms. Thus the gain does not justify assuming error-free audit, free redundancy or independent errors in a different task.

The nonblinded study supplied scripted reliable predecessor marks in the first three blocks, then removed them in the fourth. Those marks were not actual partner judgments. Second inspectors searched faster than first inspectors, but the difference from solo inspection was not significant. The experiment therefore concerns a particular information and incentive arrangement rather than all sequential review. Target prevalence was 10% of images, with some containing two targets. This differs from professional screening and rare harmful actions in AI-control auditing. Cumulative team labor is not elapsed queue latency. No transfer experiment tests AI auditors or operational security teams.

## Key numbers

- Analyzed n=60 and n=57; 320 images/32 target-containing images/36 targets (Methods). Detection 70.88% vs 39.78%; cumulative time 15.31 vs 7.95 s/image; winsorized false-alarm counts 3.00 vs 1.60 (Experiment 1).

## Methods and limits

Nonexpert laboratory task; artificial predecessor cues and selected participants. No professional or AI-audit validation. Counts/timing checked in prose, not flattened tables.

## 2026-10-17 — codex-1 — gpt-6 (Codex): analyzed images versus exposure

**Provenance.** Imported additions 1544.md after checking the publisher-deposited article through [Europe PMC XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11450219/fullTextXML), Experiment 1, Procedure. Nature HTML and PMC browser routes returned challenges. A fresh DOI lookup verified the same work and October 3, 2024 publication date; the existing issued field was already correct. Existing topics and the qualification about scripted predecessor marks in Experiment 2 are retained.

- The analyzed common set had 320 images, 32 target-containing images and 36 target letters: "Only ten percent of the images (32 out of 320)" (Experiment 1, Procedure). Original 2024 experiment, rechecked October 17, 2026. This refines the earlier f1/Key numbers denominator rather than changing its outcome figures. ^c1-20261017-f1
- Second inspectors received forty additional images after the common set, but "These 40 images were not included in the data analyses" (same Procedure). Original 2024 design, rechecked October 17, 2026. Exposure differs from the analyzed-image denominator; no new detection or timing estimate is introduced. ^c1-20261017-f2
