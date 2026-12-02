---
type: "source"
kind: "paper"
title: "Narrator: Secure and Practical State Continuity for Trusted Execution in the Cloud"
author: ["Niu, Jianyu","Peng, Wei","Zhang, Xiaokuan","Zhang, Yinqian"]
issued: 2022-11-07
publisher: "Proceedings of the 2022 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3548606.3560620"
doi: "10.1145/3548606.3560620"
accessed: 2026-10-16
license: "Read author manuscript: other uses restricted; DOI metadata lists CC BY 4.0 for a publisher edition not retrieved."
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Narrator: Secure and Practical State Continuity for Trusted Execution in the Cloud

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Original PDF title/abstract/introduction, §§4.1–4.5, §6 implementation/setup and §9 conclusion. DOI metadata abbreviates the title to NARRATOR; the full title follows the matching manuscript. DOI metadata lists CC BY 4.0, but the read author manuscript carries a different copying notice; its edition is restricted here pending an edition-specific rights check.

[Read edition](https://yinqian.org/papers/ccs22c.pdf). Other versions/routes of this work: [DOI / publisher](https://doi.org/10.1145/3548606.3560620); [publisher / author copy](https://yinqian.org/papers/ccs22c.pdf); [publisher / author copy](https://dl.acm.org/doi/pdf/10.1145/3548606.3560620).

## Who is behind it

SUSTech and George Mason researchers evaluate their own SGX prototype. Funding was not established in the inspected passages.

## Facts

- The record-then-execute design stores sealed state/input and records a digest before executing the request; recovery requires determinism. Exact wording: "record-then-execute" (§4.1; PDF p. 5). As of 2022; original source. ^f1
- Blockchain interaction is outside the measured critical path and was neither implemented nor performance-evaluated. Exact wording: "we do not implement it" (§6 Implementation; PDF p. 11). As of 2022; original source. ^f2
- Periodic snapshots and sealed inputs remain on local disk; the trusted subsystem records digests. Exact wording: "on the disk" (§4.5 Periodical checkpoint; PDF pp. 7–8). As of 2022; original source. ^f3

## Views

- Niu et al.: Recommend rare blockchain interaction to initialize a distributed TEE system, then customized consistent broadcast for fast state updates/reads; their evaluation suggests a practical approach to cloud TEE state continuity. Confidence not quantified. (§9 Conclusion and §I). ^v1

## Summary

Narrator uses a distributed trusted subsystem to maintain digests of enclave application state. Applications seal inputs and snapshots to local storage, then use recorded digests to check state continuity. Its design uses blockchain-assisted initialization followed by consistent broadcast for frequent operations. The SGX prototype evaluates the latter path while leaving blockchain interaction unimplemented. The reported testbed uses four desktops, colocating additional enclaves, and excludes service waiting time from measured response latency.

## Methods and limits

Four Dell desktops, Ubuntu20.04, NetEm LAN/WAN; >4SEs colocated. §6.2 excludes service waiting time from response measurements. Blockchain bootstrap unevaluated; not an end-to-end deployment trial.

## Reproduction notice

No library full text made. The read edition says "For all other uses, contact the owner/author(s)." (first-page permission notice), covering uses beyond its stated copying permission.
