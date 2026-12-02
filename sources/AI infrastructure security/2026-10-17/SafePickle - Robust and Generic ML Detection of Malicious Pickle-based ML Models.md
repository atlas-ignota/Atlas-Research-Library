---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "SafePickle: Robust and Generic ML Detection of Malicious Pickle-based ML Models"
author: ["Ohayon, Hillel Ouri","Gilkarov, Daniel","Dubin, Ran"]
issued: "2026-02-23"
publisher: "arXiv"
arxiv: "2602.19818"
link: "http://arxiv.org/abs/2602.19818"
version: "v1"
license: "CC BY-NC-ND 4.0"
imported-from: "dot escher 2026-10-17/SafePickle - Robust and Generic ML Detection of Malicious Pickle-based ML Models.md"
---

# SafePickle: Robust and Generic ML Detection of Malicious Pickle-based ML Models

## Provenance
Escher draft checked against original v1 methods, evaluation and limitations; PDF Tables 1/2/4/5 visually checked. Bib drops the middle name Ouri, restored from the document's byline. No artifacts or experiment code executed.

## Who is behind it
Hillel Ouri Ohayon, Daniel Gilkarov and Ran Dubin, Ariel Cyber Innovation Center / Department of Computer and Software Engineering, Ariel University. Authors evaluate their own detector; experimental code is proprietary. No external study funding declaration was identified.

## Facts
- Static features use "normalized opcode frequencies" extracted using pickletools (§V-A). Original February 2026 method; this is a classifier, not model-weight authentication. ^f1
- The main dataset contains "648 benign and 79 malicious models", manually labeled through static reconstruction (§VI-B). RandomForest F1 is 90.01% (Table II, PDF p.9). Original February 2026 evaluation; table row/column checked. ^f2
- In cross-dataset PickleBall evaluation, RF F1 is "81.22"%, RF true-negative rate "60.8"%, while PickleScan F1 is "86.79"% (Table IV, PDF p.10). Original February 2026 evaluation; row/column checked directly, including by the importer. ^f3
- The availability section says experiment code "is proprietary" (§X). The discussion leaves evaluation against manipulated opcode distributions for future work (§VII). Original publication-time availability and limitation, February 2026. ^f4

## Views
- The authors claim broad superiority over existing scanners (§VI-F/IX), but Table IV's PickleScan comparator exceeds RF on F1. Retain the narrower dataset-specific findings. The source does not demonstrate resilience to adaptive changes of the features it uses. ^v1

## Summary
SafePickle trains static classifiers on opcode-frequency vectors to identify malicious serialized models. Its main labeled corpus and cross-dataset evaluation provide evidence that such features can supplement fixed import lists. The internal RandomForest result is stronger than its out-of-distribution result, and the latter does not beat every comparator. A useful reading therefore separates the measured tables from broad superiority language.

The operational-malware denominator is unresolved: text alternates between six and five samples, while Table I reports five. The paper also describes nine reconstructed evasive samples but lists ten loading-path rows; those rows need not be ten distinct samples. Neither discrepancy should be silently reconciled. Proprietary experiment code restricts reproducibility, and adaptive manipulation of opcode distributions remains future work. The study supports probabilistic screening rather than guaranteed safe deserialization or model authenticity.

## Key numbers
648 benign / 79 malicious; internal RF F1 90.01% (Table II); PickleBall RF F1 81.22%, TN 60.8%, PickleScan F1 86.79% (Table IV). Operational sample count remains five/six.

## Methods and limits
Author labeling, constructed evasive samples and unpublished experiment code. Tables visually inspected rather than read from flattened extraction. No independent replication, adaptive-adversary assurance or end-to-end ingestion test.
