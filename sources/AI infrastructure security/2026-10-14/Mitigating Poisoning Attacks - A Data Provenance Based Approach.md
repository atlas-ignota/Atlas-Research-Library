---
type: source
kind: paper
title: "Mitigating Poisoning Attacks on Machine Learning Models"
author: ["Baracaldo, Nathalie", "Chen, Bryant", "Ludwig, Heiko", "Safavi, Jaehoon Amir"]
issued: 2017-11-03
publisher: "Proceedings of the 10th ACM Workshop on Artificial Intelligence and Security"
link: "http://dx.doi.org/10.1145/3128572.3140450"
doi: "10.1145/3128572.3140450"
accessed: 2026-10-14
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Mitigating Poisoning Attacks on Machine Learning Models: A Data Provenance Based Approach

**Provenance.** Primary AISec 2017 paper, found through provenance-defense searches. Read the [author-hosted PDF](https://www.cs.purdue.edu/homes/bb/nit/20_nathalie-Mitigating_Poisoning_Attacks_on_Machine_Learning_Models_A_Data_Provenance_Based_Approach.pdf), especially §§2–5, pp.104–108. DOI helper verified the shorter indexed title; the PDF title adds the subtitle used here.

**Who is behind it.** Four IBM Research authors investigate their own defense. The method assumes provenance integrity supplied by other systems, rather than implementing or attacking that collection infrastructure. It evaluates classical supervised classifiers and two prior poisoning mechanisms, not language models or a live organization. No separate funding statement was identified in the sections read.

## Facts

- The adversary's stated goal is to "reduce the overall accuracy" of the classifier (§2, p.104). As of November 2017; original threat model, rather than a targeted backdoor whose clean accuracy is preserved. ^f1
- The experiments give compromised devices "only poisonous data points" (§5, p.106), with equal per-device contributions. As of publication; original simulation design, making provenance segments strongly correlated with poison status. ^f2
- Under the first poisoning mechanism, "50% or more" compromised devices defeats the accuracy improvement of both provenance filtering and the calibrated-RONI baseline (§5.1, p.108). As of publication; original result in that configuration, not a general threshold for all provenance defenses. ^f3
- Evaluation reserves 5,000 legitimate points: "5000" (§5, p.106). As of publication; original independent benchmarking-set size, distinct from the smaller trusted set used by the defenses. ^f4

## Views

- Baracaldo and colleagues argue that grouping records by a provenance feature amplifies the measurable harm of a compromised source and reduces retraining relative to testing individual records. They also warn that segment size affects false-positive costs and suggest further research on segmentation (§§3–5). No universal security claim or calibrated confidence interval is supplied. ^v1

## Summary

This work adds provenance information to a statistical poisoning defense. It does more than verify signatures: records are grouped by source-related metadata, then the defender compares classifiers trained with and without each group. A group is suspicious when removing it improves the chosen performance metric. For fully untrusted data, the same group's records are also removed from the evaluation set so it cannot manipulate its own assessment.

The experiments show that this extra structure can outperform calibrated RONI. However, the useful structure is assumed: honest devices supply legitimate records and compromised devices supply poisoned ones. The measured target is aggregate classification accuracy under attacks designed to degrade that accuracy. A conditional backdoor that performs normally on the assessment distribution need not create the signal this test looks for. This is Library inference from the objective and algorithm, not an adaptive bypass demonstrated in this paper.

The paper is therefore evidence that provenance can improve a particular poisoning detector when source identity aligns with attack structure. It is not evidence that any correctly recorded contributor can be declared safe. An insider controlling a small, dispersed contribution, or distributing a payload among otherwise useful records, would require a new evaluation with the real grouping, trusted-set coverage and acceptance rule. The study also exposes a concrete limitation: a sufficiently contaminated comparison baseline can leave both tested defenses unable to restore accuracy. No authenticated approval workflow, execution proof or independent hidden-behavior audit is evaluated alongside the filter.

## Key numbers

- 5,000 independent legitimate benchmark points (§5; f4).
- First attack: no accuracy improvement once at least half the devices are compromised (§5.1; f3).
- The synthetic first-attack experiment averages 20 repetitions; the MNIST-based second attack averages five trials (§§5.1–5.2).

## Methods and limits

- Two pre-existing SVM poisoning mechanisms; synthetic two-feature data and MNIST digits 0/4. Not a transformer or targeted hidden-objective evaluation.
- Provenance collection is trusted, and attack concentration in source segments is favorable to this defense. Defense-aware poison optimization is not reported.
- No full text made: the PDF's ACM notice explicitly conditions posting, including "to post on servers", on prior permission and/or a fee (p.103). The short note and link preserve access without reproducing the document.
