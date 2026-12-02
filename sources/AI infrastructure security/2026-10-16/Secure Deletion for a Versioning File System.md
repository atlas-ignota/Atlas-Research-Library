---
type: source
kind: paper
title: Secure Deletion for a Versioning File System
author:
  - Peterson, Zachary N. J.
  - Burns, Randal
  - Herring, Joe
  - Stubblefield, Adam
  - Rubin, Aviel D.
issued: 2005
publisher: USENIX Association
venue: 4th USENIX Conference on File and Storage Technologies (FAST 05)
pages: 143–154
link: https://www.usenix.org/conference/fast-05/secure-deletion-versioning-file-system
original: https://www.usenix.org/legacy/event/fast05/tech/full_papers/peterson/peterson_html/index.html
edition: FAST 2005 proceedings HTML; original five-author byline retained
accessed: 2026-10-16
tier: 2
areas:
  - AI infrastructure security
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Secure Deletion for a Versioning File System

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Read original HTML byline, version-chain/secret-sharing sections and trace-method passages; figures/proofs not independently validated.

Read source: [original](https://www.usenix.org/legacy/event/fast05/tech/full_papers/peterson/peterson_html/index.html).

## Who is behind it

Johns Hopkins researchers; NSF/DOE/IBM-supported; evaluate their own ext3cow design.

## Facts

- Randomized-key deletion across all versions requires overwriting "all stub occurrences" in the version chain (§3.3.1). Original 2005 construction analysis; single-version and all-version deletion differ. ^f1
- For copies leaving its secure-deletion environment, the paper allows "no assurance" of destruction (§3.3.2). Original 2005 scope boundary, including remote copies/backups. ^f2

## Views

- Peterson and colleagues favor small deletion metadata rather than overwriting fragmented shared data, reasoning from version-chain complexity and performance; security depends on managed-copy and destruction assumptions. ^v1

## Summary

The design separates deletion of one file version from deletion of every version that can reconstruct the same content. The checked randomized-key construction requires finding and overwriting all relevant stubs, while copies leaving the controlled environment remain outside its assurance. These are useful boundaries for evaluating cryptographic deletion claims. The performance prototype does not demonstrate that every copy has been inventoried or that modern devices actually destroy every key or share. The work supports a design argument about versioned storage, rather than universal erasure certification for accelerators or model weights.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

Historical filesystem construction and selected trace-method passages; no modern accelerator/model-weight experiment, adversarial recovery certification or independent proof check. Actual destruction and managed-copy boundaries remain assumptions.
