---
type: "source"
kind: "paper"
title: "Malicious ML Model Detection by Learning Dynamic Behaviors"
author: ["Nambiar, Sarang","Pradhan, Dhruv","Soremekun, Ezekiel"]
issued: "2026-04-21"
publisher: "arXiv"
doi: "10.48550/arXiv.2604.19438"
link: "http://arxiv.org/abs/2604.19438"
arxiv: "2604.19438"
edition: "arXiv v1; registry states under review, no final proceedings edition verified"
license: "CC BY-NC-SA 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/html/2604.19438v1"
---

# Malicious ML Model Detection by Learning Dynamic Behaviors

## Provenance

Dot Escher draft sampled against arXiv v1 Table 5 and the surrounding evaluation discussion; repository artifacts were not executed. This pass did not reproduce the scanner.

## Who is behind it

The authors introduce and evaluate their own DynaHug detector. Selected model-hub artifacts and constructed injections provide prototype evidence, not an independent deployment audit.

## Facts

- Text-generation cohort: detected "25/25" known malicious artifacts and 1,986/2,000 injected examples; flagged 1/2,025 benign artifacts (Table 5). Original source; as of 2026-04-21. ^f1

- Feature-extraction cohort detected "13/17" known malicious artifacts; 18/2,017 benign artifacts were flagged (Table 5). Original source; as of 2026-04-21. ^f2

## Views

- Library assessment: keep real-artifact, injected-artifact and benign denominators separate. Aggregate accuracy conceals important differences in coverage. ^v1

## Summary

The task-specific table separates naturally encountered malicious artifacts from injected examples and benign models. That separation matters: very high aggregate detection includes thousands of injected examples, while the naturally malicious cohorts are much smaller. The feature-extraction cohort misses four of seventeen known malicious artifacts even though its combined recall is high. These results support behavioral inspection as an additional model-artifact screening layer. They do not establish the probability that an arbitrary malicious upload will be detected, or that executing suspicious artifacts for observation is safely contained. Counts for benign artifacts are false flags within the selected cohort, not operational alerts per day or an end-to-end incident response rate.

## Key numbers

Text generation: 25/25 known malicious, 1,986/2,000 injected, 1/2,025 benign flagged. Feature extraction: 13/17 known malicious, 18/2,017 benign flagged (Table 5; f1–f2).

## Methods and limits

Inspected original Table 5 counts and narrative. Corpus selection, injection realism, containment, adaptive evasion and platform effectiveness were not independently validated.
