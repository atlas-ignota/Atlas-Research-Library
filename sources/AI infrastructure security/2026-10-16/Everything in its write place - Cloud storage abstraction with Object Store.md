---
type: "source"
kind: "article"
title: "Everything in its write place: Cloud storage abstraction with Object Store"
author: ["Xing, Lawrence"]
issued: 2022-10-11
publisher: "Dropbox Engineering"
link: "https://dropbox.tech/infrastructure/abstracting-cloud-storage-backends-with-object-store"
original: "https://dropbox.tech/infrastructure/abstracting-cloud-storage-backends-with-object-store"
edition: "Original engineering blog article, October 11, 2022"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Everything in its write place: Cloud storage abstraction with Object Store

## Provenance
Original article imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://dropbox.tech/infrastructure/abstracting-cloud-storage-backends-with-object-store.

## Who is behind it
Dropbox's technical blog; Xing describes its internal implementation. Firsthand operational access, provider interests.

## Facts

- Each AES256 block encryption key is per object and wrapped BEK is stored in MySQL metadata. Exact wording: "unique per object" (Encryption). As of 2022-10-11 article; Original source’s study, design or operational account; not independently replicated. ^f1
- Initial compaction-based deletion depended on a regularly and quickly running walker; the author reports compaction bugs and non-guaranteed batched deletion. Exact wording: "Compaction bugs required forensics" (DELETE). As of 2022-10-11 article; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- The provider calls crypto-shredding instantaneous deletion for compliance purposes. Weight: an architecture account, not an independent deletion audit (DELETE). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Dropbox describes an internal object-storage abstraction and its evolution away from compaction-dependent deletion. Per-object encryption and separately stored key metadata create a way to distinguish logical deletion from later reclamation of ciphertext space. The account also documents difficulties in the older compaction workflow. Those details give the article more evidential value than an unqualified claim of instantaneous deletion, but it remains a provider description of architecture. It does not independently test recovery of deleted objects or inventory every key-bearing backup, cache or prior plaintext copy. The rollout initially concerned non-file data, with additional migrations still planned. This supports asking which decryption material was retired and where, rather than treating a completed metadata operation as complete erasure.

## Key numbers

- One object-specific encryption key per object (Encryption). No recovery-test denominator or verified deletion-completeness fraction is supplied by the engineering article.

## Methods and limits
No recovery attempts or deletion-success denominator are reported. Key-metadata backups, replicas, cached keys and previously copied plaintext are not audited here.
