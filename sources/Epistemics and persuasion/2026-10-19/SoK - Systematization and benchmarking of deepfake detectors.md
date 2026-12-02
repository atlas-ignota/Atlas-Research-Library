---
type: source
kind: paper
title: "SoK: Systematization and Benchmarking of Deepfake Detectors in a Unified Framework"
author: ["Le, Binh M.", "Kim, Jiwon", "Woo, Simon S.", "Moore, Kristen", "Abuadbba, Alsharif", "Tariq, Shahroz"]
issued: 2024-01-09
publisher: "arXiv"
arxiv: "2401.04364"
link: "http://arxiv.org/abs/2401.04364"
accessed: 2026-10-19
license: "arXiv perpetual non-exclusive license (v4 listing)"
tier: 2
bib: verified
retracted: false
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
status: unreviewed
standing: noncanonical
---

# Systematization and benchmarking of deepfake detectors

## Provenance

Found through CSIRO's 2025 release; [v4, March 2, 2025](https://arxiv.org/html/2401.04364v4) methods/results read, with PDF. EuroS&P 2025 accepted version of this work; initial preprint dates to 2024.

## Who is behind it

Sungkyunkwan University and CSIRO Data61 researchers; academic open-detector evaluation, not vendor accuracy reporting.

## Facts

As of v4, 2025-03-02.

- Sixteen detectors selected under “Open Source with Model Weights” and generalization criteria (§IV-A); closed proprietary systems excluded. ^f1
- Black-box set retained “513 genuine and 1,383 manipulated clips” from online videos, excluding 104 face-extraction failures (§IV-B). Original evaluation of previously collected links, not random incoming traffic. ^f2
- “no detector achieved an AUC over 70%” in that set, despite some high F1 scores (§V-A3). Original results; AUC is ranking discrimination, not percent correctly classified. ^f3

## Views

- Authors recommend broad metrics and white-, gray- and black-box evaluation (§VI). ^v1

## Summary

Controlled generation, conventional benchmarks and circulated media produce different performance. High F1 can coexist with poor discrimination on the imbalanced real-world set.

## Key numbers

- 1,896 retained clips; 16 detectors (§IV).

## Methods and limits

First clip per video; face-processing exclusions. This is not a named commercial-tool comparison. Interpret alongside newer multimodal Deepfake-Eval-2024.
