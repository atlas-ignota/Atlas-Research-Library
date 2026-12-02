---
type: source
kind: paper
title: "Attestable Builds: Compiling Verifiable Binaries on Untrusted Systems using Trusted Execution Environments"
author: ["Hugenroth, Daniel", "Lins, Mario", "Mayrhofer, René", "Beresford, Alastair R."]
issued: 2025-11-19
venue: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security (CCS '25)"
publisher: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
pages: "4514–4528"
edition: "Author-hosted 15-page proceedings edition"
doi: "10.1145/3719027.3765128"
related-arxiv: "2505.02521"
link: "http://dx.doi.org/10.1145/3719027.3765128"
related-link: "https://arxiv.org/abs/2505.02521"
license: "CC BY-NC-SA 4.0"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Attestable Builds - Source-to-Binary Integrity and Trusted Dependencies.md"
---

# Attestable Builds: Compiling Verifiable Binaries on Untrusted Systems using Trusted Execution Environments

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Complete proceedings text read; extended appendices and implementation uninspected. Related arXiv identity is not the edition read.

The importer checked facts f2 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.digidow.eu/publications/2025-hugenroth-ccs/Hugenroth_2025_CCS25_AttestableBuilds.pdf). Bibliography verified with the library bib helper using `10.1145/3719027.3765128`; identifier lookup and retraction flag succeeded.

## Who is behind it
Hugenroth, Lins, Mayrhofer and Beresford are university systems-security researchers evaluating their own prototype. Academic and industry-supported research incentives favor the proposed build architecture; this is not an independent implementation audit.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- The AWS Nitro prototype compiled 11 selected targets, including Linux kernel and Clang, with "no source code changes" (§§4.1–4.2, 8). Source as of 2025. ^f1
- Each target/configuration ran "three times"; means were reported (§4.3). Source as of 2025. ^f2
- Across nine small and two large targets, host/containerd baseline took 1h22m; enclave/containerd 1h34m (+14%), enclave/gVisor 2h14m (+62%), excluding "42.1s" average startup/boot (§4.3). Source as of 2025. ^f3
- Tamarin verified the "underlying protocol" under stated trust assumptions, not implementation correctness (§§5–5.1). Source as of 2025. ^f4

## Views
Authors propose complementing reproducible builds (§8). Real builds support feasibility, not an independently audited secure implementation; they evaluate their own design with industry-supported funding. ^v1

## Summary
Attestable Builds connects a source snapshot and declared build environment to a produced binary through TEEs and attestation. Actual builds support feasibility and quantify costs; formal analysis addresses the protocol under explicit assumptions. Neither establishes implementation correctness or source safety. The comparison depends on sandbox choice and separates startup overhead from build duration.

## Key numbers and locations
- 11 selected targets; three repetitions per configuration. Build totals: 1 h 22 min baseline, 1 h 34 min enclave/containerd, 2 h 14 min enclave/gVisor; 42.1 s average startup/boot excluded (§4.3; f 1–f 3).

## Methods and limits
Four-vCPU/16-GiB enclaves for small targets; 16-vCPU/64-GiB for large targets (§4.3). Security requires trusted attestation, toolchains, base image, sandbox and witnessed log (§§3.2, 3.5). Source correctness is not established. Multi-vendor composition and revocation extensions are proposals, not evaluated deployments (§§3.4, 7).

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f2 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
