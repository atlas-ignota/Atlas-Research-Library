---
type: "source"
kind: "paper"
title: "Self-Encrypting Deception: Weaknesses in the Encryption of Solid State Drives"
author: ["Meijer, Carlo","van Gastel, Bernard"]
issued: 2019-05
publisher: "2019 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP.2019.00088"
doi: "10.1109/sp.2019.00088"
original: "https://cs.ru.nl/~cmeijer/publications/Self_Encrypting_Deception_Weaknesses_in_the_Encryption_of_Solid_State_Drives.pdf"
venue: "2019 IEEE Symposium on Security and Privacy"
accessed: 2026-10-16
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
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

# Self-Encrypting Deception: Weaknesses in the Encryption of Solid State Drives

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://cs.ru.nl/~cmeijer/publications/Self_Encrypting_Deception_Weaknesses_in_the_Encryption_of_Solid_State_Drives.pdf.

## Who is behind it
Radboud University and Open University researchers.

## Facts

- JTAG modification of password-validation routine in RAM bypassed both ATA security and TCG Opal on tested Crucial MX 100. Exact wording: "MX100 unlocks with any password" (§VI-A, PDF p.6). As of historical tested devices, reported 2019; original reverse engineering/experiment ^f1
- Recovery of old unprotected crypto-blob and DEK demonstrated on Samsung 840 EVO after protection enabled. Exact wording: "successfully demonstrated this attack in practice" (§VI-E, PDF p.10). As of historical tested devices, reported 2019; original reverse engineering/experiment ^f2

## Views

- Authors call that recovery opportunity mostly theoretical and favor independently auditable encryption. Weight: firmware demonstrations challenge advertised protection, but results vary by model/configuration (§§VI-E, VII; Table I). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The authors reverse engineer encryption in selected solid-state drives and demonstrate weaknesses that depend on firmware and configuration. The retained cases concern bypassing password protection or recovering key material after a change in protection state. They challenge advertised assurances for those devices, but do not establish a current-market prevalence or show that a completed cryptographic sanitization command failed. Physical access and device-specific analysis are important parts of the threat model. A numeric key-blob-location adjunct from the draft is omitted because the extracted inequality glyph was not visually resolved. The note therefore keeps the directly checked demonstrations while avoiding an uncertain frequency claim. Validation of key lifecycle remains separate from observing that encryption is enabled.

## Key numbers

- Two device-specific demonstrations are retained (§VI-A, PDFp.6;§VI-E, PDFp.10). The draft's approximately1-in-20 key-location comparison is omitted because its inequality glyph was unresolved.

## Methods and limits
Reverse engineering and physical device access; historical models, not modern-fleet prevalence. Stale-key recovery after password setup is not evidence that completed cryptographic sanitization failed. Import limitation: unverified table/figure-derived adjuncts from the draft are omitted; the two retained Facts are supported by original prose.
