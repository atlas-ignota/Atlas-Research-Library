---
type: "source"
kind: "paper"
title: "SADRA: Sound Capability-based Access Control System for Resource-Disaggregated Architectures"
author: ["Rasifard, Hamed","Khojasteh, Amir Farahani","Nemati, Hamed","Backes, Michael"]
issued: "2026-09-25"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.31119"
arxiv: "2609.31119"
accessed: "2026-10-16"
license: "arXiv perpetual non-exclusive license"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2609.31119v1"
---

# SADRA: Sound Capability-based Access Control System for Resource-Disaggregated Architectures

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2609.31119v1). Scope: v1 byline/license, §3 TCB assumptions and §8.3 implementation/formal-analysis boundary. Also read conclusion/interpretation passages cited in Views.

## Who is behind it

Saarland, CISPA and KTH researchers evaluate their proposed architecture/prototype; funding unverified.

## Facts

- The authors assume the "TCB executes correctly", including management components capable of altering controller state (§3; original v1 assumptions, 2026-09-25). ^f1
- About 11K and 9K controller VHDL lines lie "outside the scope" of formal analysis (§8.3; original v1 implementation description, 2026-09-25). ^f2

## Views

- Rasifard et al. argue dual hardware boundaries enable access control without trusting host software (§9); no calibrated confidence stated. ^v1

## Reading limits

Attack trial counts, revocation latencies, identity/recovery proofs and hostile reset experiments were not audited.
