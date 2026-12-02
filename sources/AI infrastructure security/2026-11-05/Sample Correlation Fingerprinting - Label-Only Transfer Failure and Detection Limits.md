---
type: "source"
kind: "paper"
title: "Are You Stealing My Model? Sample Correlation for Fingerprinting Deep Neural Networks"
author:
  - "Guan, Jiyang"
  - "Liang, Jian"
  - "He, Ran"
issued: 2022
publisher: "Advances in Neural Information Processing Systems 35"
pages: "36571-36584"
doi: "10.52202/068431-2650"
link: "https://doi.org/10.52202/068431-2650"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Query-based model integrity and tamper detection"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://papers.neurips.cc/paper_files/paper/2022/file/ed189de2611f200bd4c2ab30c576e99e-Paper-Conference.pdf"
---

# Are You Stealing My Model? Sample Correlation for Fingerprinting Deep Neural Networks

## Provenance
Original NeurIPS 2022 PDF, fourteen physical pages with printed pp. 1–14. Table 4 was checked against a rendered p. 9. DOI metadata also identifies an arXiv version, 2210.15427. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Jiyang Guan, Jian Liang and Ran He, CAS Institute of Automation and University of CAS. Funding includes NSFC U21B2045/U20A20223 and Beijing Nova Z211100002121108. Authors evaluate their own fingerprint method and frame benefits for ownership protection.

## Facts
- SAC tests a preidentified suspect through "the output of the suspect model" (§3.1, p. 4). This is behavioral similarity, not cryptographically authenticated weights or discovery of hidden deployments. As of 2022. Original author-reported study. ^f1
- Experiments train "5 models each architecture" for attack and irrelevant-model categories (§4.1, p. 6), with independent-model negative controls. Extraction covers four architectures; transfer uses VGG. As of 2022. Original author-reported study. ^f2
- Label-only full-layer transfer has AUC 0.0 versus 1.0 with probabilities (Table 4, p. 9): "SAC fails in Transfer-A". AUC is a ranking measure, not a measured 100% false-negative rate at an operational threshold. As of 2022. Original author-reported study. ^f3
- SAC-m's 4.45 seconds on CIFAR10 is time "to form our fingerprint" (§4.3), not end-to-end detection latency. As of 2022. Original author-reported study. ^f4

## Views
- Guan and colleagues argue that sample-output correlations can identify derivative models across several model modifications. They acknowledge the label-only Transfer-A failure (§4.3). Proposed ownership-protection benefits are not proof that copying is prevented or a service can be stopped. ^v1

## Summary
Sample Correlation fingerprinting compares the outputs of an original model with those of a preidentified suspect model. It is a black-box behavioral test, without access to the suspect architecture. The study uses small image-classification models, several extraction architectures and independently trained negative controls. Five models per architecture are trained in the relevant experimental categories (§4.1). The threat model already supplies a candidate service to query, so the method is not a discovery process for hidden deployments and does not cryptographically authenticate weights.

The output interface is a significant boundary. In Table 4, full-layer Transfer-A has AUC 1.0 when probabilities are available but 0.0 with smoothed label-only outputs. The authors explicitly describe SAC failing in that setting. AUC measures ranking over tested score distributions; it is not a measured one hundred percent false-negative rate at a chosen deployment threshold. Likewise, the 4.45 seconds reported for SAC-m on CIFAR10 is fingerprint formation time, not end-to-end detection latency (§4.3, Table 5). Tested adversarial training and transformations do not exhaust adaptations targeting the fingerprinting method. The experiment does not establish LLM lineage, production false-alarm calibration or ongoing deployment monitoring. Its results are useful evidence about behavioral ownership tests and their interface sensitivity, with operational custody and enforcement left outside the demonstrated endpoint.

## Key numbers
- 5 models per architecture in relevant categories (§4.1).
- Transfer-A AUC: label-only 0.0 versus probability access 1.0 (Table 4, p. 9).
- SAC-m CIFAR10 fingerprint formation 4.45 seconds (§4.3, Table 5).

## Methods and limits
Original image-classification experiments and negative controls, not an LLM or field deployment study. Source reports multiple models; no claim of absent repetition is made. Code/results not independently replicated.

## Other versions
- The bibliographic helper identifies the open preprint at https://arxiv.org/abs/2210.15427; the original NeurIPS PDF was read here.
