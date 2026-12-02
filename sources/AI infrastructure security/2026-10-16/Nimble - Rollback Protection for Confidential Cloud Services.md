---
type: "source"
kind: "paper"
title: "Nimble: Rollback Protection for Confidential Cloud Services"
author: ["Angel, Sebastian","Basu, Aditya","Cui, Weidong","Jaeger, Trent","Lau, Stella","Setty, Srinath","Singanamalla, Sudheesh"]
issued: 2023-07
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi23/presentation/angel"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Nimble: Rollback Protection for Confidential Cloud Services

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: USENIXtitle/abstract/BibTeX plus author PDFtitle/introduction, quorum/receipt passage, implementation, HDFS/disaster and acknowledgments.

[Read edition](https://www.cs.ucr.edu/~trentj/papers/osdi23.pdf). Other versions/routes of this work: [publisher / author copy](https://www.usenix.org/conference/osdi23/presentation/angel); [publisher / author copy](https://www.cs.ucr.edu/~trentj/papers/osdi23.pdf); [publisher / author copy](https://eprint.iacr.org/2023/761).

## Who is behind it

Microsoft Research, Penn State, MIT and University of Washington researchers evaluate their own system. ARL and NSF supported the Penn State authors.

## Facts

- Clients require a majority of valid endorser signatures and use a nonce to reject stale read_latest receipts. Exact wording: "a quorum is a majority" (§4 overview, PDF p. 5). As of 2023; original source. ^f1
- Endorsers cannot restart; loss of a majority’s volatile state preserves the acceptance rule but stops service. Exact wording: "endorsers cannot be restarted" (§9.1; PDF p. 14). As of 2023; original source. ^f2
- The C++ endorser implements the core protocol without reconfiguration; the Rust version implements the full protocol. Exact wording: "no reconfiguration" (§6 Implementation; PDF p. 9). As of 2023; original source. ^f3

## Views

- Angel et al.: Argue cloud rollback protection should keep trusted code small/auditable and reuse existing storage services; separate safety inside TEE from liveness outside TCB. Confidence not quantified. (§1). ^v1

## Summary

Nimble adds rollback protection to storage-backed confidential services through small trusted endorsers and verifiable receipts. A client checks an attested endorser configuration, a majority of signatures and a fresh nonce for reads. Reconfiguration transfers the relevant state while finalizing old endorsers. The source separates safety from availability: majority volatile-state loss stops acceptable responses. Its Rust and C++ implementations cover different protocol subsets, and the HDFS integration batches operations before recording them.

## Key numbers

A quorum is a majority of endorsers (§4; ^f1).

## Methods and limits

SGX/SEV-SNP implementations. §7.5 Nimble-HDFS records one entry per100operations, authors say peak vulnerability window tens of ms. Physical/side-channel issues outside §2 scope. Trusted TEE/code assumptions, no independent reproduction in this check.
