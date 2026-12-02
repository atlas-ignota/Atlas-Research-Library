---
type: "source"
kind: "paper"
title: "Verifiable and Provably Secure Machine Unlearning"
author: ["Eisenhofer, Thorsten","Riepel, Doreen","Chandrasekaran, Varun","Ghosh, Esha","Ohrimenko, Olga","Papernot, Nicolas"]
issued: "2025-04-09"
publisher: "2025 IEEE Conference on Secure and Trustworthy Machine Learning (SaTML)"
pages: "479–496"
link: "http://dx.doi.org/10.1109/SaTML64287.2025.00033"
original: "https://eisenhofer.me/data/eisenhofer-25-verifiable.pdf"
doi: "10.1109/satml64287.2025.00033"
arxiv: "2210.09126v3"
edition: "March 5, 2025 arXiv v3; author-hosted 2025 paper"
accessed: "2026-10-16"
bib: "verified"
areas: ["AI infrastructure security","AI security and control"]
topics: ["Unlearning robustness and capability recovery"]
tier: 1
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://doi.org/10.15223/policy-029"
imported-from: "dot escher 2026-10-16/Verifiable and Provably Secure Machine Unlearning.md"
---

# Verifiable and Provably Secure Machine Unlearning

## Provenance

Escher draft checked against author-hosted original §§IV–VII; root additionally read the abstract, methods/discussion and rendered Tables I–II. DOI helper matches the SaTML work. Author PDF has 18 physical pages; no replication or independent proof audit.

## Who is behind it

Eisenhofer, Riepel, Chandrasekaran, Ghosh, Ohrimenko and Papernot are affiliated with BIFOLD/TU Berlin, CISPA, UIUC, Microsoft Research, Melbourne, and Toronto/Vector. They propose and evaluate their own construction.

## Facts

- Deterministic admissible functions obtain randomness from "a suitable seed" in hyperparameters/state (§IV, physical PDF p. 4). Original 2025 construction links commitments across training/unlearning iterations; this is a protocol assumption and design. ^f1

- Agreed functions must be "semantically meaningful" (§IV, PDF p. 5); erasure would require an "additional proof of secure data erasure" (§VII.A, p. 11). Original 2025 scope: prescribed computation and record exclusion do not independently establish all-copy physical erasure. ^f2

- Model-capacity tests use "100 training points with 10 features each" (§VI.B, PDF p. 11), three epochs and tiny one-hidden-layer networks. Table II's four-neuron row gives proving 24m16s/verifying 6m42s; root visually checked row/column alignment. Original small-model experiment, not frontier-scale timing. ^f3

## Views

- The authors frame verifiable unlearning as certification of an evolving computation history, using SNARKs and hash chains. Their security guarantee is conditional on proof soundness, collision resistance and admissible functions; future updates must also be verified to maintain exclusion. ^v1

## Summary

The paper formalizes an interactive protocol in which a service commits to an evolving dataset, model and auxiliary state. It proves training or unlearning transitions and supplies non-membership proofs for deleted records. Linking iterations prevents a server from simply reintroducing an excluded point in a later certified update. The construction shifts assurance from comparing predictions or parameters to checking a specified history.

An implementation combines Spartan proofs, hash chains and compiled arithmetic circuits for retraining, amnesiac and optimization-based unlearning. Experiments use PMLB linear-regression tasks and small synthetic model-capacity comparisons. The capacity comparison uses 100 points, ten features and three epochs; its largest network has four hidden neurons. Verified computation dominates runtime, so feasibility here does not establish practicality for frontier models.

The certified functions must themselves capture meaningful training/unlearning behavior. Proof acceptance shows compliance with that chosen relation; it does not by itself show that later deployed inference uses the certified model or that archival data/checkpoints are erased. The paper explicitly treats secure-erasure proofs as an additional mechanism. These distinctions preserve the strength of the formal lineage claim without expanding it into operational retirement assurance.

## Key numbers

- 100 points × ten features, three epochs, two/four hidden neurons (§VI.B). Four-neuron Table II row: 42,030,731 constraints, 24m16s proving, 6m42s verification (PDF p. 11, visually checked).

## Methods and limits

Small models, fixed-precision arithmetic circuits and verified-computation scalability limits. Future update checking and certified-model inference remain necessary; no independent proof validation or all-copy erasure test.

## Versions

[Published SaTML 2025 work](https://doi.org/10.1109/SaTML64287.2025.00033); [author-hosted read PDF](https://eisenhofer.me/data/eisenhofer-25-verifiable.pdf); [arXiv v3](https://arxiv.org/abs/2210.09126v3), revised 2025-03-05. DOI helper publication date is 2025-04-09. These are versions of one work.
