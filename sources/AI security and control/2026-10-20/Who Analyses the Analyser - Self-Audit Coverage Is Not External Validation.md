---
type: source
kind: paper
title: "Who Analyses the Analyser? Self-Validating LLM Hazard Analysis with Constitutional Meta-STPA"
author: ["Tetteh, Samuel", "Shrestha, Udip", "Waite, Joshua R.", "Fleming, Cody"]
issued: 2026-07-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.08054"
arxiv: "2607.08054"
edition: "arXiv v1"
accessed: 2026-10-20
license: "CC0"
tier: 2
areas: ["AI security and control"]
topics: ["AI assistance for assurance cases and hazard analysis"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Who Analyses the Analyser? Self-Validating LLM Hazard Analysis with Constitutional Meta-STPA

**Provenance.** Dot draft checked against [v1 methods and limitations](https://arxiv.org/html/2607.08054v1); bibliography helper verified identity.

**Who is behind it.** Iowa State researchers evaluate their own tool, principles and scoring criteria.

## Facts

- Scanner predicates are "intentionally lexical"; the stronger-constitution coverage jump failed deterministic rerunning, reported as "non-replication" (sections 3.2, 8). Original author findings, July 2026. ^f1
- Twenty authored probes × five conditions × three replicates yield 300 responses; the unit is the "per-probe mean" (section 7.1). These test single-turn text, excluding tool execution (section 12.3). Original design, same edition. ^f2
- Export accepts a justified human override; "Markdown and JSON are written regardless" of gate failure (section 3.5). Original design, same edition. ^f3

## Views

- Tetteh and coauthors regard the system as assistance for expert review; independent expert calibration remains outstanding (section 12.3). ^v1

## Summary

Meta-STPA applies hazard analysis to its own analysis tool and derives governance principles with enforcement points. Textual coverage, scored responses and operational enforcement have different evidential scope. The authors' corrected coverage result strengthens transparency without establishing external validity. Export controls permit override and preserve engineer-readable failing artifacts.

## Key numbers

- 300 responses; 20 probe means as analysis units (section 7.1).

## Methods and limits

No independently calibrated expert baseline; code and artifacts not inspected.
