---
type: "source"
kind: "paper"
title: "Memclave: Secure In-Memory Enclave for Untrusted Hosts"
author: ["Choudhari, Amit","van Rissenbeck, Fabian","Rossow, Christian"]
issued: "2026-08"
publisher: "USENIX Association, 35th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/choudhari"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/usenixsecurity26-choudhari.pdf"
---

# Memclave: Secure In-Memory Enclave for Untrusted Hosts

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://www.usenix.org/system/files/usenixsecurity26-choudhari.pdf); USENIX Security 2026 published paper; targeted §§3,6–7 plus acknowledgments. Selected reading; no independent reproduction.

## Who is behind it

CISPA/TU Dortmund authors evaluate their design; DFG SPP 2377 funding.

## Facts

- Trusted components include measured boot, a TPM-measured hypervisor controlling privileged PIM commands, and the on-DPU loader. "TPM-backed measured-boot chain" (§3, printed p.5734 (PDF p.5), lines 227–231). original threat model, as of August 2026; read edition as of 2026-08. ^f1
- The threat model excludes denial of service, side channels, malicious/counterfeit DPU hardware, and invasive physical attacks. "We exclude DoS and side-channels." (§3, printed p.5734 (PDF p.5), lines 237–255). original scope statement, as of August 2026; read edition as of 2026-08. ^f2

## Views

- Choudhari et al. argue the approach is practical without changing PIM hardware. ^v1

## Methods and limits

No independent replication, frontier-model test or numerical overhead-table adoption.
