---
type: source
kind: standard
title: "Implementation Guidance for FIPS 140-3 and the Cryptographic Module Validation Program"
author: ["National Institute of Standards and Technology", "Canadian Centre for Cyber Security"]
issued: 2020-09-21
publisher: "Cryptographic Module Validation Program"
link: "https://csrc.nist.gov/csrc/media/Projects/cryptographic-module-validation-program/documents/fips%20140-3/FIPS%20140-3%20IG.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Implementation Guidance for FIPS 140-3 and the Cryptographic Module Validation Program

**Provenance.** Read §7.A/Table 2 and §§7.3.A–B of the official guidance, revision dated August 19, 2026. Found through Level 4 evaluation searches. Issued is its stated initial release; the assessed revision is newer. This is a companion to FIPS 140-3, not the ISO standard or a product certificate.

**Who is behind it.** NIST and the Canadian Centre for Cyber Security, the validation authorities; authoritative interpretation of module validation. The requirements concern a declared module boundary.

## Facts

- The physical-testing taxonomy separately includes "Fault induction (Level 4)" (Table 2, p.73). As of August 19, 2026; original validation guidance. ^f1
- It also includes "Tamper detection and response envelope (Level 4)" (Table 2, p.73), with test-evidence reuse dependent on equivalent coverage and response logic. Same revision; original guidance. ^f2
- The described Level 3 hardness test says "drilling or grinding motion is out-of-scope" (§7.3.B, pp.76–77). Same revision; this exclusion must not be generalized to all Level 4 testing. ^f3

## Views

- The authorities require physical test evidence to follow actual protection mechanisms and covered areas; changed mechanisms or coverage can require renewed testing (§7.A). Normative guidance, no probability of resisting a state attacker stated. ^v1

## Summary

Level 4 supplies relevant categories for tamper detection, fault induction and protective envelopes. Guidance on reuse explicitly considers hardware, firmware response logic and source/HDL evidence. A claimed physical level should therefore be assessed with its concrete implementation, boundary and tested categories.

## Key numbers

- Table 2 distinguishes Level 3+ categories from Level 4-specific categories (p.73; ^f1–^f3); tests from FIPS 140-2 may not simply be reused for FIPS 140-3 (§7.A, p.73).

## Methods and limits

Selected public guidance read, not a complete ISO test-suite audit. Individual subtest exclusions are not blanket exclusions. No inference-only accelerator or training workload is evaluated.

**Library inference.** Useful building blocks for a bespoke evaluation, provided the hostile owner, configuration/debug routes and useful training endpoint are expressly included. Erasing cryptographic secrets must also actually stop or constrain computation; that does not follow from an envelope label alone.
