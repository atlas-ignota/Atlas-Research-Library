---
type: source
kind: paper
title: "Formal verification of a realistic compiler"
author: ["Leroy, Xavier"]
issued: 2009-07
publisher: "Communications of the ACM"
link: "http://dx.doi.org/10.1145/1538788.1538814"
doi: "10.1145/1538788.1538814"
accessed: 2026-10-12
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","Formal verification of industrial and embedded control software"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Formal Verification of a Realistic Compiler

**Provenance.** Read [author manuscript](https://xavierleroy.org/publi/compcert-CACM.pdf), §§3.3–3.4, after delegated industrial review. Published in Communications of the ACM vol. 52, no. 7; on 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output.

**Who is behind it.** CompCert creator at INRIA; direct implementation expertise, project-author assessment.

## Facts

- CompCert formalization/proof comprised 42,000 Coq lines and approximately "3 person-years of work" (§3.3, manuscript p.5), reported 2009. Original development estimate. ^f1
- Of those lines, 14% defined compiler algorithms, 10% language semantics, and "The remaining 76% correspond to the correctness" proof (§3.3). Original artifact composition, 2009; not measured labor shares. ^f2

## Views

- Leroy favors implementing in Coq and extracting executable code to keep verified algorithms and executed implementation aligned (§3.4); a design rationale, not a controlled productivity claim. ^v1

## Summary

Semantic preservation supplies an unusually crisp target: the compiler should preserve behavior across language semantics. A large proof artifact dominates source size, but total labor is not partitioned by those percentages. Extraction narrows the implementation gap; parsing, assembly and linking retain separate trust obligations. This does not price arbitrary adopter intent.

## Key numbers

§3.3 supplies the size/effort and artifact fractions in Facts; no integration/maintenance labor split.

## Methods and limits

Developer retrospective; one compiler edition, not contemporary AI assistance or a specification-error census.

## Full-text availability

Posting/redistributing the manuscript "requires prior specific permission and/or a fee" (p.1). No full text made under the library rule.
