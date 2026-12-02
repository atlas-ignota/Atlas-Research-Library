---
type: source
kind: standard
title: "Security requirements for cryptographic modules"
author: ["National Institute of Standards and Technology (US)"]
issued: 2019
publisher: "National Institute of Standards and Technology (U.S.)"
link: "https://doi.org/10.6028/NIST.FIPS.140-3"
doi: "10.6028/nist.fips.140-3"
report-number: "FIPS PUB 140-3"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Security requirements for cryptographic modules — FIPS 140-3

**Provenance.** Read the final adopted FIPS PDF, especially §13 Qualifications and the incorporated-reference provisions. Found through the assigned Level 4 lead. Helper matched. Cover approval date is March 22, 2019; frontmatter retains the helper's year-only date. The 2009 draft is not this standard.

**Who is behind it.** US federal cryptographic-module standard, with validation jointly administered by NIST and the Canadian authority. Authoritative on conformance requirements, not an empirical test of an AI chip.

## Facts

- The final text explicitly states "conformance to this standard is not sufficient to ensure that a particular module is secure" (§13 Qualifications, printed p.vi). As of the 2019 adopted text; original normative qualification. ^f1
- Its scope is "Security Requirements for Cryptographic Modules" (title; requirements section). As of 2019; original scope, with requirements incorporating ISO/IEC 19790 and testing under ISO/IEC 24759 plus NIST modifications. ^f2

## Views

- NIST assigns operators responsibility for deciding whether a validated module provides sufficient protection and for accepting residual risk (§13). This is institutional guidance, not a forecast. ^v1

## Summary

FIPS 140-3 provides graded cryptographic-module requirements, including physical protection. The final FIPS document incorporates detailed ISO standards rather than reproducing all tests. Current public guidance is separately recorded in [[FIPS 140-3 Implementation Guidance - Physical security Level 4]].

## Key numbers

- Four security levels; Level 4 is the highest module security level in this standard. A section's claimed level and actual validated boundary must be checked.

## Methods and limits

Read the public FIPS and associated public guidance; did not acquire the complete ISO standards or evaluate a product certificate. Cryptographic-module validation does not inherently cover all accelerator logic, allowed model interfaces, numerical training capacity, host computation or deployment controls.

**Library inference.** A validated authentication gate can be an input to an inference-only assurance case, but its certificate alone is not a numerical bound on useful training under hostile physical ownership.
