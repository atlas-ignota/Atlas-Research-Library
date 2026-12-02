---
type: "source"
kind: "paper"
title: "Scaling symbolic evaluation for automated verification of systems code with Serval"
author: ["Nelson, Luke","Bornholt, James","Gu, Ronghui","Baumann, Andrew","Torlak, Emina","Wang, Xi"]
issued: 2019-10-27
publisher: "Proceedings of the 27th ACM Symposium on Operating Systems Principles"
link: "http://dx.doi.org/10.1145/3341301.3359641"
doi: "10.1145/3341301.3359641"
accessed: 2026-10-16
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Scaling symbolic evaluation for automated verification of systems code with Serval

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://unsat.cs.washington.edu/papers/nelson-serval.pdf). Other versions/routes of this work: [DOI / publisher](https://doi.org/10.1145/3341301.3359641); [publisher / author copy](https://unsat.cs.washington.edu/papers/nelson-serval.pdf); [publisher / author copy](https://dl.acm.org/doi/pdf/10.1145/3341301.3359641).

## Who is behind it

Byline: UW (Nelson, Bornholt, Torlak, Wang), Columbia (Gu), Microsoft Research (Baumann). Acknowledgments: NSF awards CCF-1651225, CCF-1836724, CNS-1844807 and VMware.

## Facts

- Original CertiKOS specification omits memory quota consumed by ELF loading and trusts the unverified loading implementation; the Serval port delegates ELF loading to an untrusted S-mode library. Exact wording: "ELF file as a no-op" (§6.2, PDF p.11). As of 2019; original source. ^f1
- RISC-V verification re-encodes decoded instructions and validates bytes against binary image, avoiding trust in objdump, assembler and linker. Exact wording: "original bytes" (§3.4, PDF p.7). As of 2019; original source. ^f2
- Two QEMU bugs and one Sail RISC-V specification bug were confirmed and fixed; two U54 core bugs were confirmed. Exact wording: "all confirmed and fixed by developers" (§6.4, PDF p.14). As of 2019; original source. ^f3

## Views

- Nelson et al.: Serval explicitly favors proof automation at the cost of generality. (§3.4). Confidence not quantified. ^v1

## Summary

Serval builds symbolic evaluators for automated verification of systems code and binary images. Its RISC-V path checks re-encoded instructions against original bytes. Case studies revisit modified CertiKOS/Komodo systems, uncover a specification gap around ELF loading and report emulator/specification/hardware defects encountered during validation. The authors trade expressiveness for automation, restricting code and specifications to supported finite forms. The discussed CertiKOS case is sequential; concurrent verification and DMA attacks lie outside the reported scope.

## Key numbers

Two QEMU bugs and one Sail specification bug confirmed/fixed; two U54 hardware bugs confirmed (§6.4; ^f3).

## Methods and limits

Symbolic interpreter evaluation, Rosette and constraint solver; verifiers/specifications trusted. §3.4 excludes concurrent code and requires finite systems for termination; §6.1 excludes DMA attacks. No artifact execution.

## Reproduction notice

No library full text made. The read edition says "For all other uses, contact the owner/author(s)." (first-page permission notice), covering uses beyond its stated copying permission.
