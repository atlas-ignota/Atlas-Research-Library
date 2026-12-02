---
type: "source"
kind: "paper"
title: "Logging to the Danger Zone: Race Condition Attacks and Defenses on System Audit Frameworks"
author: ["Paccagnella, Riccardo","Liao, Kevin","Tian, Dave","Bates, Adam"]
issued: 2020-10-30
publisher: "Proceedings of the 2020 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3372297.3417862"
doi: "10.1145/3372297.3417862"
accessed: 2026-10-16
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Logging to the Danger Zone: Race Condition Attacks and Defenses on System Audit Frameworks

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Title/abstract/introduction, selected design/threat model/security analysis/evaluation passages and acknowledgments.

[Read edition](https://adambates.org/documents/Paccagnella_Ccs20.pdf). Other versions/routes of this work: [DOI / publisher](https://doi.org/10.1145/3372297.3417862); [publisher / author copy](https://adambates.org/documents/Paccagnella_Ccs20.pdf); [publisher / author copy](https://www.kevliao.com/publications/kennyloggings-ccs2020.pdf).

## Who is behind it

Paccagnella, Liao, Bates: University of Illinois at Urbana-Champaign; Tian: Purdue. NSF award 1750024. Authors evaluate their own Linux prototype.

## Facts

- Commitment operations execute inside a mutual-exclusion critical section, ensuring unique key use and matching log/key order across concurrency. Exact wording: "each key is used only once" (§6.4.2, printed p.1558). As of 2020; original design. ^f1
- The reported maximum overhead belongs to the I/O-intensive application benchmarks; CPU-intensive workloads have near-zero overhead. Application results use 20-run medians. Exact wording: "up to 10.42%" (§9, printed p.1560). As of 2020; original measurements; number verified in prose. ^f2

## Views

- Paccagnella et al.: Advocate synchronous cryptographic commitment with asynchronous delivery/storage to close the precommitment race while limiting overhead. Reason: Synchronous log storage would incur prohibitive latency, and merely reducing the race would not assure synchronous integrity. (§6.3–6.4). Confidence not quantified. ^v1

## Summary

The paper demonstrates a race between an audited event and its eventual cryptographic commitment: buffered entries can be removed after occurrence but before protection. KennyLoggings therefore commits inside the kernel before syscall return while leaving delivery and storage asynchronous. A critical section coordinates evolving signing keys with event order. The evaluation measures Linux application and microbenchmark overhead. Security claims cover audited pre-compromise events under initial trust, secure key erasure and cryptographic assumptions; truncation checking requires a known terminal message.

## Key numbers

Up to 10.42% overhead in evaluated I/O-intensive application workloads; 20-run medians (§9; ^f2).

## Methods and limits

Linux 4.15.0-47 prototype, precomputed keys, microbenchmarks and application benchmarks. Guarantees pre-compromise audited events, assumes trusted initial machine/auditor, secure key erasure and cryptography. Physical and side-channel attacks excluded. Truncation audit requires a known terminal message.

## Reproduction notice

No library full text made. The read edition says "requires prior specific permission and/or a fee" (copyright block, p.1551), covering uses beyond its stated copying permission.
