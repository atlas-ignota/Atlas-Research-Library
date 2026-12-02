---
type: source
kind: paper
title: Towards Stricter Black-box Integrity Verification of Deep Neural Network Models
author:
  - He, Chaoxiang
  - Bai, Xiaofan
  - Ma, Xiaojing
  - Zhu, Bin B.
  - Hu, Pingyi
  - Fu, Jiayun
  - Jin, Hai
  - Zhang, Dongmei
issued: 2024-10-28
publisher: Proceedings of the 32nd ACM International Conference on Multimedia
container-title: Proceedings of the 32nd ACM International Conference on Multimedia
doi: 10.1145/3664647.3681691
link: https://dx.doi.org/10.1145/3664647.3681691
original: https://www.researchgate.net/publication/385306181_Towards_Stricter_Black-box_Integrity_Verification_of_Deep_Neural_Network_Models
accessed: 2026-10-16
license: https://www.acm.org/publications/policies/copyright_policy#Background
tier: 3
areas:
  - AI infrastructure security
topics: ["Remote attestation of AI inference"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards Stricter Black-box Integrity Verification of Deep Neural Network Models

## Provenance

Escher draft imported; selected [original](https://www.researchgate.net/publication/385306181_Towards_Stricter_Black-box_Integrity_Verification_of_Deep_Neural_Network_Models) passages checked by reader and parent; no replication.

## Who is behind it

HUST, SJTU and Microsoft researchers evaluate their design; NSFC-funded.

## Facts

- MiSentry requires "white-box access" for generation; verification uses top-1 labels and public distribution trusts a third party (§4.1). Original 2024 design. ^f1
- BIVBench stops modification "once the objective is met" (§3.2). Original 2024 benchmark procedure, not independent deployments. ^f2

## Views

- He et al. favor detecting benign changes too; behavioral sensitivity remains bounded by probe exposure. ^v1

## Methods and limits

Selected author-uploaded paper passages. Supplement, artifacts and Table 1 image uninspected; no LLM/live-service validation. Copyright notice requires permission "to post on servers or to redistribute to lists"; no full text.
