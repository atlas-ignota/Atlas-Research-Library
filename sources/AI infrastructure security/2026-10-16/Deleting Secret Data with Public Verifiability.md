---
type: "source"
kind: "paper"
title: "Deleting Secret Data with Public Verifiability"
author: ["Hao, Feng","Clarke, Dylan","Zorzo, Avelino Francisco"]
issued: 2016-11-01
publisher: "IEEE Transactions on Dependable and Secure Computing"
link: "https://doi.org/10.1109/TDSC.2015.2423684"
doi: "10.1109/tdsc.2015.2423684"
original: "https://repositorio.pucrs.br/dspace/bitstream/10923/22151/2/Deleting_Secret_Data_with_Public_Verifiability.pdf"
edition: "IEEE TDSC 13(6), November/December 2016, pp. 617–629; online publication April 16, 2015"
venue: "IEEE Transactions on Dependable and Secure Computing"
accessed: 2026-10-16
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deleting Secret Data with Public Verifiability

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://repositorio.pucrs.br/dspace/bitstream/10923/22151/2/Deleting_Secret_Data_with_Public_Verifiability.pdf.

## Who is behind it
Newcastle/PUCRS security researchers; EPSRC/ERC-supported; evaluate their own design.

## Facts

- Failure evidence consists of a signed deletion commitment plus a subsequently recovered key, not proof that no other copy exists. Exact wording: "verifying the failure" (§ 1.3, p.619). As of 2015 online publication / 2016 issue; Original source’s study, design or operational account; not independently replicated. ^f1
- Audit reveals symmetric encryption and MAC keys for one encryption-session correctness check, not a storage scan. Exact wording: "one DHIES session" (§ 4.2.4, p.622). As of 2015 online publication / 2016 issue; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors advocate trust-but-verify. Weight: an accountability design, not an independently exercised cloud-deletion audit (§ 7, p.628). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The proposed deletion service combines cryptographic key handling with receipts that can make a later-discovered failure attributable and publicly checkable. That accountability property is narrower than positive proof that no secret survives anywhere. The audit checks specified behavior for a cryptographic session; it does not inventory storage or scan for every prior plaintext or key copy. The prototype demonstrates selected operations within a trusted-device model. Targeted hardware compromise, prior secret backups and random-number generation remain important assumptions or limitations. This work is useful for interpreting what a deletion receipt can establish. The import does not validate the hardware mechanism independently, and the reported receipt should not be treated as certification of complete model-weight or key retirement.

## Key numbers

- One DHIES session is exposed by the encryption-correctness audit (§ 4.2.4, p.622). This is a session-level check, with no measured fraction of all surviving storage copies.

## Methods and limits
Model excludes targeted devices and secret plaintext backups; hardware compromise is assumed uneconomic (§ 4.1). Failure evidence cannot distinguish signing-key compromise from deleted-key recovery (§ 6.3). Random-number-generator auditing remains future work (§ 7).

## Reproduction
No full-text companion: "republication/redistribution requires IEEE permission" (first-page footer). Personal use is permitted, while redistribution is reserved.
