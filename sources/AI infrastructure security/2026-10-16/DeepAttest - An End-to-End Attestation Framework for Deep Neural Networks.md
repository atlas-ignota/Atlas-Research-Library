---
type: "source"
kind: "paper"
title: "DeepAttest: An End-to-End Attestation Framework for Deep Neural Networks"
author: ["Chen, Huili","Fu, Cheng","Rouhani, Bita Darvish","Zhao, Jishen","Koushanfar, Farinaz"]
issued: "2019-06-22"
publisher: "Proceedings of the 46th International Symposium on Computer Architecture"
link: "https://dx.doi.org/10.1145/3307650.3322251"
doi: "10.1145/3307650.3322251"
accessed: "2026-10-16"
license: "ACM personal/classroom-copy permission; redistribution requires permission"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.microsoft.com/en-us/research/uploads/prod/2019/05/DeepAttest.pdf"
---

# DeepAttest: An End-to-End Attestation Framework for Deep Neural Networks

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.microsoft.com/en-us/research/uploads/prod/2019/05/DeepAttest.pdf). Scope: Original PDF title/byline/rights, §3.2 assumptions, §4.2 workflow and acknowledgments; selected passages. Also read conclusion/interpretation passages cited in Views. The helper abbreviates the title; the document supplies the fuller title above. Same identifier/work. The PDF requires permission "to post on servers or to redistribute to lists" (p.1 copyright notice). No full text made.

## Who is behind it

UCSD/Microsoft authors evaluate their own design; ONR and AFOSR MURI funding.

## Facts

- The specified workflow says the queried DNN "is suspended" while TEE fingerprint attestation runs (§4.2, PDF p. 6; original 2019 design). ^f1
- The assumptions include a hardware "trusted timestamp" for the case where the OS may be corrupted, alongside two OS-assisted cases (§3.2, PDF p. 4; original 2019 design). ^f2

## Views

- Chen et al. advocate configurable security/overhead trade-offs for device-level DNN usage control (§8); no calibrated confidence stated. ^v1

## Reading limits

Hardware-overhead and Gaussian-noise results were not checked. Paper pages are identified by physical PDF position because printed folios were absent in checked text.
