---
type: "source"
kind: "paper"
title: "WeSee: Using Malicious #VC Interrupts to Break AMD SEV-SNP"
author: ["Schlüter, Benedict","Sridhara, Supraja","Bertschi, Andrin","Shinde, Shweta"]
issued: "2024-05-19"
publisher: "2024 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP54263.2024.00262"
doi: "10.1109/sp54263.2024.00262"
arxiv: "2404.03526"
accessed: "2026-10-15"
license: "https://doi.org/10.15223/policy-009"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# WeSee: Using Malicious #VC Interrupts to Break AMD SEV-SNP

## Provenance

Imported from `dot escher 2026-10-15/WeSee - Privileged-Host Interface and Mitigation Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

ETH Zurich security researchers evaluate their own attack; peer-reviewed, without independent replication established here.

## Facts

- Using privileged-host #VC notifications, Linux demonstrations recovered kTLS keys, bypassed firewall enforcement and obtained guest-root access (§§3.3,6–7). Measurements were "averaged over 3 experiments" (PDF p.13), on EPYC 9124/Linux 6.5.0. Original, 2024. As of 2024-05-19; original source statement. ^c2imp20261015-60-f1

- Initial Linux mitigation still allowed an eight-byte leak: "can still leak 8 bytes" (§9.1,PDF p.15). Original, 2024. As of 2024-05-19; original source statement. ^c2imp20261015-60-f2

## Views

Schlüter et al. favor restricting host-controlled notifications (§9.2). Their analysis finds Enarx's instruction validation sufficient and Coconut's restricted-injection patch protective (§8.1). Reader assessment: strong mechanism evidence, not comprehensive TEE security or a current-cloud vulnerability assessment. ^c2imp20261015-60-v1

## Summary

Secure cryptography and spec-conforming guest software are assumed; page-fault observation remains available (§3.3). Oak exploits were untested; Coconut end-to-end exploitation was not achieved; Windows impact remained unknown (§8). Azure's protection is Microsoft's report, not independent validation (§8.2). No TDX/CCA exploit demonstrated here (§10).

## Key numbers

- Using privileged-host #VC notifications, Linux demonstrations recovered kTLS keys, bypassed firewall enforcement and obtained guest-root access (§§3.3,6–7). Measurements were "averaged over 3 experiments" (PDF p.13), on EPYC 9124/Linux 6.5.0. Original, 2024. As of 2024-05-19; original source statement.

- Initial Linux mitigation still allowed an eight-byte leak: "can still leak 8 bytes" (§9.1,PDF p.15). Original, 2024. As of 2024-05-19; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://benschlueter.com/assets/paper/WeSee.pdf
