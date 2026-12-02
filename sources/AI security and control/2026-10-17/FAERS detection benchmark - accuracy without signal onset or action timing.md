---
type: "source"
kind: "paper"
title: "Performance of Pharmacovigilance Signal-Detection Algorithms for the FDA Adverse Event Reporting System"
author: ["Harpaz, Rave","DuMouchel, William","LePendu, Paea","Bauer-Mehren, Anna","Ryan, Patrick","Shah, Nigam H."]
issued: "2013-02-11"
publisher: "Clinical Pharmacology & Therapeutics"
link: "https://doi.org/10.1038/clpt.2013.24"
doi: "10.1038/clpt.2013.24"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Medical safety signals and intervention clocks"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Performance of Pharmacovigilance Signal-Detection Algorithms for the FDA Adverse Event Reporting System

**Provenance.** Primary manuscript read by delegated reader via [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3857139/); root checked indexed primary results and affiliations. Author names expanded from the byline; DOI helper uses initials.

**Who is behind it.** Stanford/Oracle/OMOP/Janssen researchers; NIH support and Oracle data/software; no conflicts declared.

## Facts

- Retrospective benchmark: 4,784,337 AERS reports through 2011Q3, 394 reference drug-event pairs over four outcomes; AUC 0.71–0.83 (Results, Data/Effectiveness). "394 test cases" (Results, Data). Original benchmark, not operational new-signal discovery. ^f1
- At threshold two, "EB05 will yield a sensitivity of 0.36 and a specificity of 0.96" (Results, Performance at fixed points; Table 3 checked by reader). Known-reference classifications are not regulatory-action rates. ^f2

## Views

- Authors favor adjusting for confounding/masking and selecting thresholds to reflect error costs, while limiting generalization beyond the studied outcomes (Discussion). ^v1

## Summary

Several statistical scores classify known positive/negative drug-outcome associations; regression generally outperformed disproportionality approaches. Accuracy varies by outcome.

## Key numbers

- Report/reference denominators and AUC: f1; operating point: f2.

## Methods and limits

This is real-data retrospective benchmarking, distinct from simulation and prospective deployment. Reference labels partly inherit spontaneous-report evidence. No signal onset or signal-to-action delay was evaluated; accumulated postwarning reporting may affect measured accuracy.
