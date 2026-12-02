---
type: source
kind: paper
title: "TeleSparse: Practical Privacy-Preserving Verification of Deep Neural Networks"
author: ["Maheri, Mohammad M", "Haddadi, Hamed", "Davidson, Alex"]
issued: 2025-10
publisher: "Proceedings on Privacy Enhancing Technologies"
volume: "2025"
issue: "4"
pages: "861–880"
doi: "10.56553/popets-2025-0161"
arxiv: "2504.19274"
link: "http://dx.doi.org/10.56553/popets-2025-0161"
accessed: 2026-10-22
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/TeleSparse - Private-Weight Verification Costs and Commitment Limits.md"
---

# TeleSparse

## Provenance

Imported Escher draft; DOI helper verifies matching bibliography, licence and retraction flag. Parallel reader inspected the [published PDF](https://petsymposium.org/popets/2025/popets-2025-0161.pdf); importer reviewed quoted text and visually checked Tables 1/3 on printed p. 871. [arXiv preprint](https://arxiv.org/abs/2504.19274) is another edition, not separately read. Selected methods/privacy passages checked; proofs and code not validated.

## Who is behind it

Imperial/LASIGE researchers assess their method; disclosed support includes UKRI, CHIST-ERA and Portuguese FCT/LASIGE.

## Facts

- As reported October 2025; original CPU experiments: ResNet-20/CIFAR-100 at 50% sparsity reduces average proving time 564→307 seconds versus EZKL; "ZK Accuracy" falls 67.9%→67.2% (Tables 1, 3, p. 871). ^f1
- As reported October 2025; original design: weights occupy fixed columns; commitments are "included in the verification key" (§4.2, p. 866; Appendix E, p. 877). ^f2
- As reported October 2025; original privacy model permits sparsity-ratio "known leakage"; architecture/input/output are public (§§3, 7.1, pp. 864, 873). ^f3

## Views

- Authors propose sparsification/teleportation to reduce proof costs. Organizational approval requires a trusted key-to-model association; this last point is importer inference. ^v1

## Summary

Proofs bind the transformed, quantized model to its key. Cost reductions trade against accuracy; they do not demonstrate approval workflow or serving-host theft protection.

## Key numbers

- 564→307 seconds; 0.7 percentage-point ZK accuracy reduction (p. 871).

## Methods and limits

- CPU measurements; Tiny-ViT averages 24 splits, without experimental recursive composition (Table 2; §6).
