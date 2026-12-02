---
type: "source"
kind: "paper"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "Deep Neural Exposure: You Can Run, But Not Hide Your Neural Network Architecture!"
author: ["Arefin, Sayed Erfan","Serwadda, Abdul"]
issued: "2021-06-17"
publisher: "Proceedings of the 2021 ACM Workshop on Information Hiding and Multimedia Security"
link: "https://doi.org/10.1145/3437880.3460415"
doi: "10.1145/3437880.3460415"
tier: 2
bib: "verified"
retracted: false
---

# Deep Neural Exposure: You Can Run, But Not Hide Your Neural Network Architecture!

## Provenance
Read the six-page [author-hosted paper](https://sayederfanarefin.github.io/assets/pdf/paper_deep_neural.pdf), especially §§3–4 and conclusion. DOI helper matched. Page 1 requires permission "to post on servers or to redistribute to lists"; no shared full text made.

## Who is behind it
Texas Tech researchers study architecture IP leakage and evaluate their own classifier. No funding statement established in the inspected text. Their threat model is an adversarial end-user controlling the host, input selection and competing applications, rather than a remote network observer.

## Facts

- Six power-related readings are collected on one RTX2060 using GPU-Z at a configured "100 samples per second" (§3.2, p.3). As of June 2021 paper; original acquisition description, not proof of independent hardware refresh at that rate. ^f1
- The ten-known-architecture experiment reaches "82.81%" accuracy with varied ImageNet inputs (Table 3, p.4). Original controlled classification, same edition. ^f2
- Unseen variants mapped into seven represented families reach "42%" (§4.2.2, p.5); the introduction instead says up to 41%. Original result/reporting discrepancy, same edition. This is family assignment, not identification of an unfamiliar exact architecture. ^f3
- When the classifier is trained on all 32 variants, accuracy is "64.17%" (§4.2.3, p.6). Original known-variant test, same edition. ^f4

## Views

- Arefin and Serwadda flag concurrent application operations as potentially blurring the DNN signature (conclusion). Their suggested relevance to proprietary applications is a hypothesis beyond the controlled host experiment. ^v1

## Summary
Software-readable power signals distinguish some known networks, but the transition to held-out variants is much weaker than the principal closed-candidate result. A provider could in principle construct reference traces, yet this experiment assumes control over the input and avoids competing graphics work. It does not validate an always-on classifier over mixed cloud workloads.

## Key numbers

- 82.81% over ten known architectures; 42% over unseen variants assigned to seven known families; 64.17% over 32 trained-on variants (f2–f4).

## Methods and limits

Random-forest classification on one desktop and older GPU. No cross-device transfer, confidential-computing experiment, batching evaluation or intentional camouflage test. GPU-Z sampling configuration is not a fleet-monitoring access or bandwidth guarantee. The 41%/42% discrepancy remains unresolved.
