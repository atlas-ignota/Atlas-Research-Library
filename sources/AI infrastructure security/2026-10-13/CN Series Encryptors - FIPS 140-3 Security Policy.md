---
type: source
kind: report
title: "CN Series Encryptors — FIPS 140-3 Non-Proprietary Security Policy"
author: ["Senetas Corporation Ltd."]
issued: 2025
publisher: "Senetas Corporation Ltd.; hosted by NIST"
link: "https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp4869.pdf"
report-number: "SP-CN4010-CN4020-CN6010-CN6100-CN6110-CN6140-CN9100-CN9120 v1.02"
accessed: 2026-10-13
license: "Notice allows reproduction and distribution whole and intact, including copyright notice."
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering","Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CN Series Encryptors — FIPS 140-3 Non-Proprietary Security Policy

**Provenance.** June 16, 2025 revision; read selected architecture, approved-mode, branding and zeroization sections, with [CMVP record #4869](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4869) and [vendor PQC page](https://www.senetas.com/cybersecurity-challenges/post-quantum-encryption/). Full document not read.

**Who is behind it.** Vendor-authored validation policy; CMVP independently records scope/status. Product marketing is separate.

## Facts
- Thales is the "master worldwide distributor" of the same Senetas appliances (§1, p.5). As of revision; original manufacturer identification. ^f1
- Tamper response uses "DISCARD ensuring no user data is output" and destroys keys (§9.3, p.64). As of revision; original mechanism description. ^f2
- CMVP #4869 is historical, "Replaced by certificate #5432" (Details); it records overall FIPS 140-3 Level 3 and 10 Mb/s–100 Gb/s rates (Description), initial validation November 6, 2024 and update November 14, 2025 (Validation History). As of access; original registry. Replacement record could not be opened. ^f3
- Vendor claims deployment of "full NIST FIPS 203 and FIPS 204 PQC standards in hardware" (PQC page, solution section). As of access; self-report, not proof those modes fall within #4869. ^f4
- Policy scope is firmware "5.5.0 and 5.5.1 only" (§1, p.5); configurable bypass is described separately (§4.2, p.40). As of June 2025 revision; original scope/architecture description. ^f5

## Views
- Senetas promotes firmware agility and hybrid cryptography; no SL5 paired-system evaluation is reported. ^v1

## Summary
These are implemented standalone network-encryption appliances rather than a proposal to invent inline encryption. The historical CMVP record identifies an overall FIPS 140-3 Level 3 hardware module and Ethernet capacities from 10 Mb/s to 100 Gb/s. It also records exclusions for operational-environment and non-invasive-security sections. Procurement must resolve the replacement certificate and exact firmware configuration rather than rely on a generic product-family certification claim.

For current SL5 integration, two separable questions matter. First, the June policy documents physical protection and tamper-triggered key destruction. Second, the later vendor page claims implemented standardized post-quantum algorithms. Those statements should not be merged into an assertion that every current PQC mode was validated in this policy. The policy restricts its validation to firmware 5.5.0/5.5.1; its own architecture permits configurable bypass, which needs explicit operational control.

Manufacturer diversity also needs care. Senetas and Thales branding can denote the same manufacturer and security implementation. Buying one of each therefore supplies no evidence of SL5's independent-supplier layers. The library's separate SINA note supplies another implementation lead, but this pass establishes no jointly tested pair. No public engineering budget, order lead time or complete SL5 acceptance record was recovered. Existing appliances make integration plausible; they do not settle cryptographic diversity or ongoing assurance.

## Key numbers
- 10 Mb/s–100 Gb/s; overall Level 3 (CMVP Description/Details; f3).
- Firmware 5.5.0/5.5.1 only (§1, p.5; f5).

## Methods and limits
Documentation/registry comparison, not testing. Certificate #4869 is historical; #5432 remains unchecked. No cost, schedule or OC5 attack trial. Full text wanted for a later lane; preserve the whole-and-intact reproduction notice.

## Full-text availability — 2026-10-13

The security policy permits reproduction only whole and intact; this text conversion omits figures/layout. The notice permits only a "whole and intact" reproduction. The original PDF remains the appropriate form for consultation.
