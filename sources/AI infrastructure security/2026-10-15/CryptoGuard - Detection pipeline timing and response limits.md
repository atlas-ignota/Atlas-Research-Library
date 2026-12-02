---
type: "source"
kind: "paper"
title: "CryptoGuard: Lightweight Hybrid Detection and Response to Host-based Cryptojackers in Linux Cloud Environments"
author: ["Park, Gyeonghoon","Kim, Jaehan","Choi, Jinu","Kim, Jinwoo"]
issued: "2025-08-24"
publisher: "Proceedings of the 20th ACM Asia Conference on Computer and Communications Security"
container-title: "Proceedings of the 20th ACM Asia Conference on Computer and Communications Security (ASIACCS '25)"
page: "1617–1631"
doi: "10.1145/3708821.3736186"
link: "http://dx.doi.org/10.1145/3708821.3736186"
arxiv: "2510.18324v1"
edition: "Accepted author manuscript, arXiv v1 posted October 21, 2025; conference August 25–29, 2025"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/html/2510.18324v1"
---

# CryptoGuard: Lightweight Hybrid Detection and Response to Host-based Cryptojackers in Linux Cloud Environments

## Provenance

Dot Escher draft checked against the accepted author manuscript, arXiv v1, §§4.2–4.3 and 4.6. Conference DOI metadata refers to the same work, published before the arXiv posting; artifacts and remediation execution were not tested.

## Who is behind it

University authors evaluate their own Linux cryptojacker detector. This is prototype research with academic novelty incentives.

## Facts

- Across "100 test cases", collection-plus-classification averaged approximately 85 seconds: two ~35-second collections and 2.68/11.87-second inferences (§4.6). Original source; as of 2025-08-24. ^f1

- Testbed: "50 VMs" on one physical machine; "123 ELF files" executable out of 139 samples (§§4.2–4.3). Original source; as of 2025-08-24. ^f2

## Views

- The authors call the approximately 85-second latency reasonable because cryptojackers need sustained mining (§4.6). Library assessment: that reasoning does not transfer automatically to faster harmful workloads. ^v1

## Summary

CryptoGuard combines coarse collection with a second, more detailed detection phase. Its timing result includes collection as well as inference, avoiding the common mistake of reporting only classifier execution. In the testbed, two approximately 35-second collection periods dominate the roughly 85-second pipeline. That endpoint starts with the measured detection workflow, not necessarily infection, and it is not a measured deadline for successful containment. The executable-malware cohort also excludes samples that failed in the testbed. The results support comparing collection costs and detection stages for sustained mining. They do not establish early interruption of rapid replication or irreversible harmful actions.

## Key numbers

100 timing cases; ~35 + 2.68 + ~35 + 11.87 seconds, reported as approximately 85 seconds (§4.6; f1). 50 VMs and 123 executable samples (§§4.2–4.3; f2).

## Methods and limits

One physical host ran 50 KVM VMs; 123 of 139 candidate malware files executed in the testbed (§§4.2–4.3). The timing sample has 100 test cases (§4.6). No field response-success rate was verified.
