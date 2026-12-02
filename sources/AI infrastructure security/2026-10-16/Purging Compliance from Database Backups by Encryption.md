---
type: "source"
kind: "paper"
title: "Purging Compliance from Database Backups by Encryption"
author: ["Scope, Nick","Rasin, Alexander","Lenard, Ben","Wagner, James","Heart, Karen"]
issued: 2022-02
publisher: "Journal of Data Intelligence"
link: "https://www.rintonpress.com/journals/doi/JDI3.1-4.html"
doi: "10.26421/jdi3.1-4"
original: "https://www.rintonpress.com/xjdi3/xjdi3-1/149-168.pdf"
edition: "Journal 3(1), pp. 149–168; publisher issue dated February 2022, PDF header says 2021. Expanded journal version, not DEXA 2021."
venue: "Journal of Data Intelligence"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Purging Compliance from Database Backups by Encryption

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.rintonpress.com/xjdi3/xjdi3-1/149-168.pdf. Verified issue date is February 2022; the PDF header says 2021. This is the journal article, not a separate DEXA 2021 paper.

## Who is behind it
DePaul/New Orleans database researchers; evaluate their own framework.

## Facts

- Separate production encryptionOverview not evaluated; backups must also be purged to avoid indefinite key copies. Exact wording: "it must be separately backed up" (§ 5.1, printed p.165). As of February 2022 journal issue; original method and stated evaluation limit ^f1
- Malicious insiders who previously copied keys/data and forensic recovery explicitly excluded. Exact wording: "compliance rather than security" (§ 1, printed p.151). As of February 2022 journal issue; original scope statement ^f2

## Views

- Authors propose practical fine-grained backup purging. Weight: restoration demonstrations, not independent proof that all replicas or snapshots were erased (§ 6). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The paper explores fine-grained expiration of data retained in database backups by separating decryption information from the archived data. Its restoration experiments concern a cooperative compliance setting, rather than an adversary that preserves plaintext or usable keys. The key store creates its own backup and purge obligations, which the authors explicitly discuss. A successful restore with selected rows absent therefore establishes a narrower property than the destruction of every recoverable copy. The prototype's storage arrangement and future work on separate services and consistency also constrain transfer to production. The verified bibliographic year follows the publisher's 2022 issue; the read PDF's conflicting header is recorded as an edition discrepancy instead of silently replacing the citation date.

## Key numbers

- The adopted findings are scope and key-backup obligations (§ 1, p.151;§ 5.1, p.165). The prototype's row-removal counts are not promoted as evidence that all physical copies were sanitized.

## Methods and limits
Prototype key storage shares the database (§ 3). Physical key sanitization is outside scope (§ 3.4); cross-database and asynchronous consistency remain future work (§§ 5.3–5.4). Policy changes are not automatically retroactive (§ 1).
