---
type: source
kind: standard
title: "Guidelines for media sanitization"
author: ["Chandramouli, Ramaswamy", "Hibbard, Eric A."]
issued: 2025-09-26
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.SP.800-88r2"
doi: "10.6028/nist.sp.800-88r2"
report-number: "NIST SP 800-88r2"
accessed: 2026-10-15
license: "Not subject to copyright in the United States; attribution requested"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# NIST SP 800-88 Revision 2: Guidelines for media sanitization

**Provenance.** Official September 2025 final PDF, discovered through the media-erasure lead. Delegated reader examined the relevant sections; parent read the frontmatter, §§3.2.2–3.2.5 and §§4.5–4.6 and checked the conversion. Bibliography verified using the prescribed DOI helper; the document's byline restores Hibbard's middle initial. Supersedes [Rev. 1](https://doi.org/10.6028/NIST.SP.800-88r1), not a second contemporary standard. Related clarification: [[NIST media sanitization FAQ - Cloud and selective cryptographic erase]]. Full text: NIST SP 800-88 Rev 2 - Guidelines for media sanitization - Full text.

**Who is behind it.** NIST guidance coauthored by NIST's Ramaswamy Chandramouli and Samsung Semiconductor's Eric A. Hibbard. Storage-industry expertise is relevant to implementation; this is general guidance, not a model provider's compliance audit. The authority statement excludes automatic application to national-security systems without the relevant approval.

## Facts

- Cryptographic erase (CE) cannot sanitize pre-existing unencrypted target data. Backup and escrow copies require "a separate ISM sanitization policy" (§3.2.2, p.13). As of September 2025; NIST guidance referring to ISO/IEC 27040, not an observed cloud deletion. ^f1
- Key sanitization must encompass recoverable copies: "all copies of the target cryptographic keys must be able to be sanitized" (§3.2.3, p.14, attributing ISO/IEC 27040). The next page addresses unwrapped keys in volatile memory/registers and keys recoverable through external KMS or escrow. As of September 2025; NIST's account of that standard, whose full text was not read. ^f2
- CE traceability should identify storage areas, algorithms, wrapping, key lifecycle, escrow/injection and error handling. External-KMS documentation must reflect "potential sources for key recovery" (§3.2.5, pp.16–17). As of September 2025; original NIST guidance. ^f3
- Verification checks execution/completion and errors; validation decides whether the outcome adequately protects the target data. NIST states that "elaborate sampling of an ISM’s contents" after clear/purge is unnecessary unless organizational policy requires it (§4.5.1, p.24). As of September 2025; original guidance, not a mandatory forensic recovery challenge. ^f4
- A certificate should identify media, method, technique, tool/version, verification and validators (§4.6, pp.25–26). NIST warns that broken lifecycle tracking means "sanitization records will only show that specific ISM were sanitized", rather than establishing coverage of all media introduced into the environment (p.26). As of September 2025; original warning about coverage. ^f5

## Views

- NIST recommends an enterprise sanitization programme with tracking, verification, validation and documented acceptance of residual confidentiality risk. It defines sanitization relative to a level of recovery effort, not an absolute mathematical proof of nonexistence. ^v1
- Library inference: applying this to weights requires matching every relevant storage/key domain and its recoverability to the artifact inventory. A certificate for one disk or key, or a successful KMS command, cannot establish that unlisted backups, plaintext caches or partner copies disappeared. NIST explicitly supplies the tracking caveat, but does not report such a weight-specific audit. ^v2

## Summary

Revision 2 is a programme standard for protecting sensitive information through storage sanitization. It covers modern logical storage as well as physical media and separates clear, purge and destroy. Cryptographic erase is especially relevant where a cloud customer cannot overwrite or destroy the physical device.

The evidence chain has two distinct requirements. First, the erasure technique must actually make the target data infeasible to recover. CE depends on encryption history, appropriate cryptography, all relevant keys and the removal of recovery paths. Backup, escrow, external KMS copies and previously unwrapped keys require explicit treatment. Second, the organization must show that the identified targets cover the media it handled.

Verification and validation do not automatically mean an adversarial recovery attempt. Tool completion, anomaly checks, media condition and appropriateness to the sensitivity can support acceptance; elaborate content sampling is not required by default. Therefore, a claim to follow SP 800-88 should be accompanied by the organization's chosen policy, actual target boundary, key-recovery analysis, certificates and exception records. This document offers the method for evaluating those records, not evidence that a frontier developer applied it to all model copies.

## Key numbers

- Three sanitization methods: clear, purge, destroy (§3.1).
- Ten categories of additional CE traceability information (§3.2.5, p.16).
- No required model-copy count or weight-deletion success rate; none measured here.

## Methods and limits

Technical guidance with references to ISO/IEC 27040 and other standards, not an empirical evaluation. The helper bibliography reports September 26; the cover gives September 2025. Relevant sections were closely read; the full-text conversion preserves the remaining sections for future reading. Do not cite this as an endorsement of key revocation without checking recoverable keys and plaintext copies.

## 2026-10-17 — codex-2 — gpt-6: retired and warranty-returned media

**Provenance.** Re-read §§3.1.1–3.1.3 and 4.3.3–4.3.4 in the official full-text conversion; DOI helper rerun and title verified. This addition concerns physical media leaving custody, supplementing the existing key/inventory account.

### Facts

- Clear covers user-addressable locations and simple noninvasive recovery through the normal interface (§3.1.1, pp.8–9). NIST warns that flash spare cells/wear leveling make it infeasible to sanitize all previous data with ordinary user writes: "cannot support directly addressing all areas" (p.9). Original guidance, September 2025, not a measured recovery rate. ^c2f1
- Destruction can be needed when failure makes other methods ineffective, but ordinary damage is insufficient: drilling or bending "may only partly damage the ISM" (§3.1.3, p.11). Original technical warning; broken hardware is not automatically sanitized. ^c2f2
- Media exchanged under warranty and not returned to the organization are "out of organizational control" (§4.3.4, p.22). By contrast, securely transported maintenance media can remain controlled if contracts specifically protect confidentiality. Original NIST classification, September 2025; the two arrangements must not be collapsed. ^c2f3
- Purge preserves potentially reusable media while resisting state-of-the-art laboratory recovery (§3.1.2, p.10); destroy makes media unusable (§3.1.3, p.11). Exact distinction: "potentially reusable state". Original guidance. Neither method is evidence of an actual recovered-copy incident. ^c2f4

### Views

- NIST advises matching the method to media technology and confidentiality; warranty return is a control transfer that requires an appropriate sanitization decision. Its scope does not establish what survives on a powered-down GPU or that a particular provider actually implemented these controls. ^c2v1

Related empirical and vendor records: [[Morgan Stanley Smith Barney - SEC device disposal order 2022]], [[Remembrance of Data Passed - Disk sanitization study 2003]], [[HPE Defective Media Solutions - Retention and GPU exclusions]], [[Seagate - Media sanitization during product returns 2016]].
