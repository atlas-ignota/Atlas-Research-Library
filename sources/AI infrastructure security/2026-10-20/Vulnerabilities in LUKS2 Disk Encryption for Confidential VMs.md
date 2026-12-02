---
type: "source"
kind: "webpage"
title: "Vulnerabilities in LUKS2 disk encryption for confidential VMs"
author: ["Hess, Tjaden"]
issued: "2025-10-30"
publisher: "Trail of Bits"
link: "https://blog.trailofbits.com/2025/10/30/vulnerabilities-in-luks2-disk-encryption-for-confidential-vms/"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Vulnerabilities in LUKS2 disk encryption for confidential VMs

**Provenance.** Imported from dot escher's Vulnerabilities in LUKS2 Disk Encryption for Confidential VMs.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Storage-write access prerequisite; author says no indication of exploitation in wild. Researcher disclosure, not independent exploitation record. Exact excerpt: "vulnerabilities in eight different confidential computing systems" (opening paragraph). As reported in the edition dated 2025-10-30; Original vulnerability-discoverer report ^f1
- Project frameworks remediated before publication according to author; cryptsetup mitigation partial and Confidential Containers feature not in production. Exact excerpt: "partial mitigation introduced in cryptsetup v2.8.1" (opening disclosure summary). As reported in the edition dated 2025-10-30; Researcher's coordinated-disclosure account; production claim attributed to Confidential Containers ^f2

## Views

- CVMs invert usual host/guest trust assumptions. Author recommends authenticated/validated storage metadata and acknowledges Oasis bounty plus commercial audit/office-hours services. No model theft/fleet adoption measured. Source authors/organization: Hess, Tjaden. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Trail of Bits disclosed LUKS 2 metadata trust flaws affecting eight CVM frameworks, requiring storage-write access. The October 2025 account says frameworks patched before publication, while cryptsetup 2.8.1 only partly mitigated the issue and a Confidential Containers feature was not production-used. The author advocates persistent-state validation and rejection of vulnerable attestation versions. These are discovered vulnerabilities and reported fixes, not observed fleet revocation or weight-custody outcomes.

Storage-write access prerequisite; author says no indication of exploitation in wild. Researcher disclosure, not independent exploitation record. Project frameworks remediated before publication according to author; cryptsetup mitigation partial and Confidential Containers feature not in production.

## Methods and limits

Full post prose; code/images/patches not independently executed or reviewed Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://blog.trailofbits.com/2025/10/30/vulnerabilities-in-luks2-disk-encryption-for-confidential-vms/)

## Reproduction

© 2026 Trail of Bits. No All rights reserved or restrictive reproduction notice found in extracted post or captured HTML

Vulnerabilities in LUKS 2 Disk Encryption for Confidential VMs - Full text
